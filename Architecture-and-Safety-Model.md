# Architecture and Safety Model

jrs-hotfix is built so that a server is never left in an unknown or half-changed state. Every change is planned, journaled and reversible. The normative design is [`docs/spec.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec.md) (0.1) and [`docs/spec-customized-servers.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-customized-servers.md) (0.2 and 0.3, with a section on where the built tool differs from the design and why); decisions are recorded in [`docs/decisions/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/decisions).

jrs-hotfix was split out of [jrsctl](https://github.com/robertgorsuch/jrsctl): its engine, platform layer, snapshots, official-package reader, service steps and guided menu were copied and trimmed, and everything that needed the server's credentials, the database or the vendor's buildomatic was cut. It is one Maven module, one jar, with no SQLite: the journal is a file.

## Packages

| Package (`com.jaspersoft.jrshotfix.…`) | Owns |
|---|---|
| `engine` | `Plan`, `Step`, `Runner`, retry, cancellation, `Journal`, `RunLock`, `Recovery`, the plan fingerprint |
| `platform` | All file and process I/O: file ops for Windows and Linux, `Durability` (fsync discipline), disk space, the service controllers (Windows service, systemd, `ctlscript`, `catalina`, manual), Tomcat process finding and lock detection, `server.xml`, the install scan, code pages |
| `home` | The home directory, `settings.json`, detection, the installed build (`WEB-INF/internal/jasperserver-pro.properties`), the last home used |
| `state` | `ledger.json`, `FileJournal` (`run.json` + `journal.jsonl`), stored plans |
| `snapshot` | Snapshot manifests and payloads, verified as written and before and after a restore |
| `pkg` | The official package reader: the outer and inner readmes, the file targets, the properties merge for installer-written files, `JarName` for superseded libraries |
| `hotfix` | The plans: apply, apply to a WAR, rollback (with cascade), record, forget; the steps of each phase; the build check; owner restore |
| `service` | Stop, start, wait for the server (the one network call), the companion database |
| `baseline`, `scan`, `merge`, `war` | Vendor baselines and the view through them, the customization scan, three-way merge (properties by key, text and XML by line, XML checks) and its workspace, WAR streaming |
| `app` | picocli commands, the guided menu, the plan printer and progress renderer, the pager, the documentation page |

```mermaid
flowchart LR
  CLI[CLI command or guided menu] --> P[Plan]
  P -->|confirm + fingerprint| R[Runner]
  R --> L[lock]
  R --> J[(runs/id/journal.jsonl)]
  R --> S[Steps]
  S --> SN[snapshots/]
  S -->|failure| C[Compensate in reverse]
  C --> SN
  S -->|record| LG[(ledger.json)]
```

## The rules

### 1. Mutations happen only inside a step

Every change is a `Step` with these parts:

- a **precheck**, which runs before anything is touched (disk space, write access, locked files, service state);
- an **`execute`** that is **idempotent**: re-running a step that half-finished completes it without repeating its effect;
- a **compensation** that undoes it. A step with no compensation is marked `irreversible()` with a written justification.

Consecutive steps form a **phase**, and every phase boundary is a rollback point. An apply has four: `verify` (nothing mutated), `backup` (snapshot written, server untouched), `apply` (restore the snapshot, restart the service), `record` (the same, and the ledger entry marked rolled back). A cascaded rollback has one phase per hotfix ([ADR-0001](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/decisions/0001-one-outage-per-cascaded-hotfix.md)).

Read-only operations (`verify`, `list`, `scan`, `merge status`, `merge show`, `runs list`, `runs show`, `settings show`) are plain functions that return a report. They never run steps. `record`, `forget`, `baseline`, `merge prepare` and `merge resolve` write the home only.

### 2. Journal before effect

`runs/<runId>/journal.jsonl` holds one line per step transition, appended and fsynced **before** the effect is reported:

```
PENDING → RUNNING → SUCCEEDED
                  → FAILED → ROLLED_BACK | ROLLBACK_FAILED
                  → SKIPPED
```

After a crash, the journal says exactly which step was in flight, so `runs resume` can re-run it and `runs rollback` can compensate it. Recovery reads `plan.json` and the journal, verifies the plan fingerprint against the settings and the installed release, and re-executes from the first step without a terminal state; every step re-checks the disk before acting, so re-execution converges. If the journal itself cannot be written, the run stops at once rather than continue unrecorded. Audit facts (the operator confirmed the checksum, a rollback was cascaded) are journal lines with their own step id.

`run.json` beside it holds the run's record (operation, start, end, state, exit code) and receives a terminal state before the Runner returns.

### 3. Snapshot before change

Every file a step will replace or delete is copied under `snapshots/<runId>/snapshot/` first, with its hash; a rollback writes `pre-rollback-<id>/` the same way. A manifest is only ever published once its payloads are on stable storage (`Durability`), so a snapshot that is visible after a crash can always roll the run back. Snapshots are verified as they are written and again before and after a restore; a damaged one is refused. File owners are restored with the files.

### 4. The ledger is the only registry

`ledger.json` has one entry per hotfix: id (`JRSHF-<release>-<date>-<time>`), release, edition, build, state (`INSTALLED`, `ROLLED_BACK`, `RECORDED`), origin (the tool, or recorded by hand), run id, snapshot, and the file list with each file's action and hashes before and after. The file list is what the overlap check (last in, first out) and the superseded-library rule read. It is written by temp file, fsync, rename, and read whole.

The build the webapp states about itself is compared with the ledger before every apply, so a webapp redeployed under the ledger, or a hotfix applied by hand, is noticed rather than built on ([Operations and Workflows](Operations-and-Workflows#hotfixes-applied-by-hand-and-redeployed-webapps)).

### 5. One run at a time

`lock` in the home is an OS file lock, so it is released even when the process dies; while held it contains the run id, pid and start time, so a contender can name the holder. A second process exits **9**. A run that never reached a terminal state blocks every mutating command (exit **8**) until it is recovered, so two runs can never interleave steps.

### 6. Service stopped for the swap

Every change under `WEB-INF` happens while the service is stopped, on Windows and on Linux. There is no replace-on-restart. jrs-hotfix drives Windows services, systemd units, `ctlscript`, `catalina` and manually managed processes; a stop or start the OS refuses fails the step at once, with the rights needed, instead of waiting for a timeout. A file still locked after the stop is named, with the holding process when the scan can see it.

### 7. Plans are inert and fingerprinted

A plan (from `--plan`, or shown before confirmation) changes nothing. After the answer it is rebuilt from its arguments; a changed fingerprint (settings, installed release, package, target files, the merge) is exit **2** naming the changed inputs. A baseline-aware apply is built from the package and `merge.json` alone, so a run interrupted and resumed uses the same merged files.

### 8. No shell, streaming only

Processes are started with arguments as lists, never as a command string and never through a shell. Packages, WARs and baselines are read as streams; no whole file is loaded into memory. All I/O goes through the platform layer, so the unit tests run every plan and step against an in-memory platform with a scripted service controller.

## Rollback scope

| Operation | Rollback |
|---|---|
| `apply` | Complete for files, verified by hash: replaced files come back, added files go, deleted and superseded files return; merged files come back byte for byte. The JSP cache is cleared again. The readme's manual steps were never run, so there is nothing of them to undo |
| `rollback` | The files as they were before the rollback are in `pre-rollback-<id>/`; a failed rollback re-applies from them and restarts the service |
| `apply --war` | The temporary output is removed; the input WAR was never modified |
| `record`, `forget`, `baseline`, `merge` | Home only: `forget` or `record` again, `baseline remove`, `merge discard` |

## Retention

`runs prune [--older-than <days>]` removes run directories and snapshots of ended runs older than the cut-off (default 30 days), hotfix baselines older than the newest two, and merges no installed hotfix was applied with. Never pruned:

- a snapshot referenced by an `INSTALLED` entry;
- anything of a run pending recovery;
- without `--include-failed`, anything of a run that failed with exit 4, since the files may still have to be restored from it.

## What is confirmed, and journaled

There is no signed bundle format. The one thing that stands in for a signature is your answer to **Does this checksum match the support portal?**, and whether it was confirmed or skipped with `--yes` is written to the journal and the run log. `--keep-superseded` is stored with the run's arguments, so a rebuilt plan keeps the choice.
