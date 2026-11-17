# Architecture and Safety Model

jrs-hotfix is built so that a server is never left in an unknown or half-changed state. Every change is planned, journaled and reversible. The normative design is [`docs/spec.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec.md) (0.1) and [`docs/spec-customized-servers.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-customized-servers.md) (0.2 and 0.3, with a section on where the built tool differs from the design and why) and [`docs/spec-no-ledger.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-no-ledger.md) (0.6: no ledger, one level of undo) and [`docs/spec-targets.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-targets.md) (0.7: the installation area, WAR directories, build hosts, `compare`, with sections on each phase as built); decisions are recorded in [`docs/decisions/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/decisions).

jrs-hotfix was split out of [jrsctl](https://github.com/robertgorsuch/jrsctl): its engine, platform layer, snapshots, official-package reader, service steps and guided menu were copied and trimmed, and everything that needed the server's credentials, the database or the vendor's buildomatic was cut. (From 0.7 jrs-hotfix patches buildomatic's files as a hotfix ships them, but it never runs buildomatic.) It is one Maven module, one jar, with no SQLite: the journal is a file.

## Packages

| Package (`com.jaspersoft.jrshotfix.…`) | Owns |
|---|---|
| `engine` | `Plan`, `Step`, `Runner`, retry, cancellation, `Journal`, `RunLock`, `Recovery`, the plan fingerprint |
| `platform` | All file and process I/O: file ops for Windows and Linux, `Durability` (fsync discipline), disk space, the service controllers (Windows service, systemd, `ctlscript`, `catalina`, manual), Tomcat process finding and lock detection, `server.xml`, the install scan, code pages |
| `home` | The home directory, `settings.json`, detection, the installed build (`WEB-INF/internal/jasperserver-pro.properties`), the last home used |
| `state` | `FileJournal` (`run.json` + `journal.jsonl`), stored plans |
| `snapshot` | Snapshot manifests and payloads, verified as written and before and after a restore |
| `pkg` | The official package reader: the outer and inner readmes, the file targets, the properties merge for installer-written files, `JarName` for superseded libraries |
| `hotfix` | The plans: apply, apply to a WAR (with `--install-out`), apply on a build host, rollback of the latest apply; the steps of each phase; the build check; the undo record; owner restore |
| `service` | Stop, start, wait for the server (the one network call), the companion database |
| `baseline`, `scan`, `merge`, `war` | Vendor baselines and the view through them, with two areas (`Area`: the webapp, and the installation's `buildomatic/` and `samples/`), the customization scan, three-way merge (properties by key, text and XML by line, XML checks) and its workspace, WAR streaming and webapp directories |
| `compare` | `compare`'s inputs (WAR, directory, distribution, package, `server`) and its two-way and three-way report, read-only |
| `app` | picocli commands, the guided menu, the plan printer and progress renderer, the documentation page |

```mermaid
flowchart LR
  CLI[CLI command or guided menu] --> P[Plan]
  P -->|confirm + fingerprint| R[Runner]
  R --> L[lock]
  R --> J[(runs/id/journal.jsonl)]
  R --> S[Steps]
  S --> SN[runs/id/snapshot]
  S -->|failure| C[Compensate in reverse]
  C --> SN
  S -->|keep the undo| U[(undo/)]
```

## The rules

### 1. Mutations happen only inside a step

Every change is a `Step` with these parts:

- a **precheck**, which runs before anything is touched (disk space, write access, locked files, service state);
- an **`execute`** that is **idempotent**: re-running a step that half-finished completes it without repeating its effect;
- a **compensation** that undoes it. A step with no compensation is marked `irreversible()` with a written justification.

Consecutive steps form a **phase**, and every phase boundary is a rollback point. An apply has four: `verify` (nothing mutated), `backup` (snapshot written, server untouched), `apply` (restore the snapshot, restart the service), `record` (its one step, `promote-undo`, "keep the undo", makes the run's snapshot the home's `undo/`; it is idempotent and has no compensation, so a crash in it is resumed). A rollback has one phase, `rollback`, whose last step, `discard-undo`, deletes `undo/`. (Before 0.6 the `record` phase wrote a ledger entry, and a cascaded rollback had one phase per hotfix; [ADR-0001](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/decisions/0001-one-outage-per-cascaded-hotfix.md) is superseded, as there is no cascade.)

A build host (0.7.0, `service.kind` `none`) runs the same phases with no service step:

| Phase | Steps | Rollback point |
|---|---|---|
| `verify` | `preflight-war` | nothing changed |
| `backup` | `snapshot` (the installation files only) | snapshot written, nothing changed |
| `apply` | `stage-files`, `assemble-war`, `check-war`, `atomic-swap`, `swap-war` | the temporary WAR removed, the installation files restored from the snapshot, the WAR put back |
| `record` | `promote-undo` | as apply, the previous undo kept |

The WAR is assembled beside itself and checked in the `apply` phase, so the phases stay contiguous. `swap-war` records both hashes in the snapshot's `war/war.json` before it moves anything, then moves the old WAR into `war/` in the run's snapshot and the checked one into its place; its compensation moves the old one back. Its rollback is `check-undo`, `restore-snapshot`, `restore-war` and `discard-undo`, with one rollback point: re-apply from the pre-rollback snapshot. `apply --war --install-out` adds `snapshot`, `atomic-swap` and `promote-undo` for the installation tree to the WAR plan, and is rolled back the same way, without `restore-war`.

Read-only operations (`verify`, `list`, `scan`, `compare`, `merge list`, `merge status`, `merge show`, `runs list`, `runs show`, `settings show`) are plain functions that return a report. They never run steps. `baseline`, `merge prepare` and `merge resolve` write the home only.

### 2. Journal before effect

`runs/<runId>/journal.jsonl` holds one line per step transition, appended and fsynced **before** the effect is reported:

```
PENDING → RUNNING → SUCCEEDED
                  → FAILED → ROLLED_BACK | ROLLBACK_FAILED
                  → SKIPPED
```

After a crash, the journal says exactly which step was in flight, so `runs resume` can re-run it and `runs undo` can compensate it. Recovery reads `plan.json` and the journal, verifies the plan fingerprint against the settings and the installed release, and re-executes from the first step without a terminal state; every step re-checks the disk before acting, so re-execution converges. If the journal itself cannot be written, the run stops at once rather than continue unrecorded. Audit facts (the operator confirmed the checksum, a hotfix was applied or rolled back) are journal lines with their own step id.

`run.json` beside it holds the run's record (operation, start, end, state, exit code) and receives a terminal state before the Runner returns. A run the operator closes with `runs abandon` (0.9.0) receives one without any step running: `FAILED` with exit 4, as a run whose rollback is incomplete, plus `abandoned: true` and a journal line saying so. A release before 0.9 reads it unchanged, and retention treats it as a failed run.

### 3. Snapshot before change

Every file a step will replace or delete is copied into the run's own directory first, with its hash: `runs/<runId>/snapshot/` for an apply, `runs/<runId>/pre-rollback-<id>/` for a rollback. A manifest is only ever published once its payloads are on stable storage (`Durability`), so a snapshot that is visible after a crash can always roll the run back. On Linux the directory is flushed after each rename as well; on Windows it is not (1.0.0), since a directory cannot be opened there and NTFS journals the rename itself. Snapshots are verified as they are written and again before and after a restore; a damaged one is refused. File owners are restored with the files. On a build host the old WAR is moved into the snapshot, not copied: the home is on the distribution's volume by default, so the undo costs no second copy, and a home on another volume needs room for the WAR, which preflight checks.

A run's snapshot lives as long as the run does. When the run ends, an apply's becomes the undo (rule 4) and any other is deleted, except after exit 4, when it is kept for the operator to restore from. 0.5 and earlier kept every snapshot under `snapshots/`.

### 4. The server is the inventory, and one apply can be undone

jrs-hotfix keeps no registry of hotfixes. The packages are cumulative, and the webapp states its build in `WEB-INF/internal/jasperserver-pro.properties`, so what is installed is read from the server, never remembered: the same build as the package is installed already, a newer one would be taken back, and both are refused before any outage ([Operations and Workflows](Operations-and-Workflows#what-is-installed)). A hotfix applied by hand, or a redeploy, is simply the build the server states.

What jrs-hotfix keeps is `undo/` in the home: the latest apply's snapshot, plus `undo.json`, written once, which names the hotfix (id `JRSHF-<release>-<date>-<time>`, release, edition, build, run, time) and lists every file it wrote or deleted with its hashes before and after, the files the merge kept, and the merge used; on a build host it lists the WAR beside the installation files, so the rollback's check refuses a WAR changed since the apply. The last step of an apply replaces `undo/` with renames on one volume, so a crash at any point converges. `rollback` checks every file against `undo.json` before the service is stopped and refuses if the server changed since the apply; after it, `undo/` is gone and there is nothing to undo. The superseded-library rule reads the baselines and `undo.json`. (Before 0.6 a ledger, `ledger.json`, listed every hotfix with a state; a 0.5 home is converted by the first mutating command of 0.6, see [Upgrading from 0.5](Compatibility#upgrading-from-05).)

### 5. One run at a time

`lock` in the home is an OS file lock, so it is released even when the process dies; while held it contains the run id, pid and start time, so a contender can name the holder. A second process exits **9**. A run that never reached a terminal state blocks every mutating command (exit **8**) until it is recovered, so two runs can never interleave steps. The lock and that check are taken in the home being written: `settings detect` writing another installation's home takes that home's (1.0.0), and checks again under it that no settings appeared there since it asked. A home that is not a folder is a precheck (exit **2**), and so is a lock that cannot be created by the commands that change a home outside a run.

### 6. Service stopped for the swap

Every change under `WEB-INF` happens while the service is stopped, on Windows and on Linux. There is no replace-on-restart. jrs-hotfix drives Windows services, systemd units, `ctlscript`, `catalina` and manually managed processes; a stop or start the OS refuses fails the step at once, with the rights needed, instead of waiting for a timeout. A file still locked after the stop is named, with the holding process when the scan can see it. A build host and a home made for WARs have `service.kind` `none`: no server runs there, and no plan for them has a service step.

### 7. Plans are inert and fingerprinted

A plan (from `--plan`, or shown before confirmation) changes nothing. After the answer it is rebuilt from its arguments; a changed fingerprint (settings, installed release, package, target files, the merge) is exit **2** naming the changed inputs. A baseline-aware apply is built from the package and `merge.json` alone, so a run interrupted and resumed uses the same merged files.

### 8. No shell, streaming only

Processes are started with arguments as lists, never as a command string and never through a shell. Packages, WARs and baselines are read as streams; no whole file is loaded into memory. All I/O goes through the platform layer, so the unit tests run every plan and step against an in-memory platform with a scripted service controller.

## Rollback scope

| Operation | Rollback |
|---|---|
| `apply` | Complete for files, verified by hash: replaced files come back, added files go, deleted and superseded files return; merged files come back byte for byte. The JSP cache is cleared again. The previous `undo/` is left as it was. The readme's manual steps were never run, so there is nothing of them to undo |
| `rollback` | The files as they were before the rollback are in `pre-rollback-<id>/`; a failed rollback re-applies from them and restarts the service, and `undo/` stays |
| `apply` on a build host | As `apply`, with no service: the temporary WAR is removed, the installation files are restored from the snapshot, and the earlier WAR is put back. `rollback` puts back both the WAR and the installation files, and refuses (exit 2) when either changed since the apply |
| `apply --war` | The temporary output is removed; the input WAR or directory was never modified |
| `apply --war --install-out` | Staging and the temporary output are removed and the installation files restored; the input was never modified. After it, `rollback --home <home>` puts the installation tree back; the output WAR stays |
| `compare` | Nothing to roll back: it changes nothing, and `--out` writes only into a new or empty directory |
| `baseline`, `merge` | Home only: `baseline remove`, `merge discard` |

## Retention

`undo/` is kept until the next apply replaces it or a rollback uses it up; nothing prunes it. A run's snapshot goes when the run ends, except after exit 4. `runs prune [--older-than <days>]` removes run directories of ended runs older than the cut-off (default 30 days), hotfix baselines older than the newest two, and merges other than the one the latest apply was made with. Never pruned:

- the undo of the latest apply, and its merge;
- anything of a run pending recovery;
- without `--include-failed`, anything of a run that failed with exit 4, or that the operator closed with `runs abandon`, since the files may still have to be restored from it.

## What is confirmed, and journaled

There is no signed bundle format. The one thing that stands in for a signature is your answer to **Does this checksum match the support portal?**, and whether it was confirmed or skipped with `--yes` is written to the journal and the run log. `--keep-superseded` is stored with the run's arguments, so a rebuilt plan keeps the choice.
