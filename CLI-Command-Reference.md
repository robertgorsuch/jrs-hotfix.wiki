# CLI Command Reference

One line per command. `jrs-hotfix <command> --help` prints the options and a worked example of each; `jrs-hotfix --docs` prints the documentation page that ships in the jar.

## Help, offline

| Command | Prints |
|---|---|
| `jrs-hotfix --help`, `jrs-hotfix <command> --help` | Usage synopsis, the options and an example |
| `jrs-hotfix --docs` | The documentation page, a screen at a time in a terminal (Space, Enter, `q`); `--no-pager` prints it at once |
| `jrs-hotfix --version` | The version |

Output wraps at 80 columns unless `COLUMNS` is exported. None of these read the settings or the server.

## Guided mode

`jrs-hotfix` on its own, in a terminal, opens a menu of eight everyday tasks: apply a hotfix, roll back a hotfix, verify a package, check the server for customizations, list installed hotfixes, record a hotfix applied by hand, recent runs and recovery, settings. The first run detects the installation and asks you to confirm it before the menu is shown. Each entry asks its questions, prints the command line it is about to run and runs that ordinary command, with the same plan, confirmation, run lock and exit code. Path prompts tab-complete. When a run is pending, the menu says so first and entry 7 offers `resume` and `rollback`. Without a terminal, or with `--non-interactive`, `jrs-hotfix` alone prints usage and exits 1.

## Commands

Key: **R** = read-only · **M** = mutating (plan, confirmation, run lock, journal, snapshot, rollback; see [Operations and Workflows](Operations-and-Workflows#how-a-mutating-run-works)) · **H** = writes the home only (no run, nothing on the server)

### Hotfixes

| Command | | Purpose |
|---|---|---|
| `verify <package.zip>` | R | Read the package and the server; say whether it applies here, what it would replace, add, delete and merge, and print the readme's manual steps. Changes nothing |
| `apply <package.zip> [--merge <mergeId>] [--on-conflict ask\|mine\|theirs\|fail] [--keep-superseded] [--plan] [--yes]` | M | Print the SHA-256 and ask whether it matches the support portal, then preflight, snapshot, stage, stop, swap, clear the JSP cache, start, wait, record. With a baseline that fits, a merge is prepared first (or `--merge` names one prepared earlier). `--keep-superseded` leaves older libraries the package brings again |
| `apply <package.zip> --war <in.war> --out <out.war> [--merge <mergeId>]` | H | Make a hotfixed WAR from a WAR; touches no server and writes no ledger entry. The output is the one file written outside the home (0.4.0; 0.3.x also wrote a `.jrs-hotfix.json` record beside it, which nothing read) |
| `rollback <id> [--cascade] [--plan] [--yes]` | M | Restore the hotfix's snapshot: replaced files come back, added files go, deleted files return. Refused when a later hotfix owns any of the same files unless `--cascade`, which rolls those back first, newest first |
| `list` | R | The build the webapp states about itself, then every ledger entry with its state (`INSTALLED`, `ROLLED_BACK`, `RECORDED`) and origin |
| `record <package.zip>` | H | Enter a package that was applied by hand into the ledger as `RECORDED`. Touches nothing on the server; such an entry has no snapshot and cannot be rolled back |
| `forget <id>` | H | Take an entry out of the ledger, for a webapp redeployed from a WAR under it. The snapshot stays until `runs prune` |

### Customized servers

| Command | | Purpose |
|---|---|---|
| `baseline list` | R | The baselines in the home, with the build each describes |
| `baseline add <war \| dir \| package.zip>` | H | Keep the vendor's files as a baseline: the release's WAR (or the directory that holds it, or an unpacked copy), or a hotfix package that is on the server. A hash of every file, and the content of the mergeable ones |
| `baseline remove <id>` | H | Remove one baseline |
| `scan [--package <package.zip>] [--war <file.war>]` | R | Compare every file of the webapp (or of a WAR) with the baseline: `vanilla` or `customized: N changed, M added, K removed`, each file with its class. With `--package`, also what the package would meet: replaced, kept or a collision |
| `merge prepare <package.zip> [--on-conflict <rule>] [--war <file.war>]` | H | Decide every file the package ships against the baseline and the site's copy ahead of the outage; write the workspace `merges/<mergeId>/` |
| `merge status [<mergeId>]` | R | Every file of a merge and its state; exit 0 when none waits for you |
| `merge show <mergeId> <path>` | R | What the site changed and what the hotfix changed in one file |
| `merge edit <mergeId> <path>` | H | Run the tool of the setting `merge.tool` on the file's three sides, then resolve |
| `merge resolve <mergeId> <path> --merged [<file>] \| --mine \| --theirs` | H | Install the merged text (the workspace's `merged` file, or `<file>`), keep the server's file, or take the hotfix's. A merged XML file is checked before it is accepted |
| `merge discard <mergeId>` | H | Remove one merge and its workspace |

### Runs and settings

| Command | | Purpose |
|---|---|---|
| `runs list` | R | Every run, newest first, and how it ended. `PENDING` means it needs recovery |
| `runs show <id>` | R | The run's record, every step transition and the stored plan's steps: exactly where it stopped |
| `runs resume <id>` | M | Continue an interrupted run from the step it stopped at |
| `runs rollback <id>` | M | Undo an interrupted run: compensate every step it completed, newest first |
| `runs prune [--older-than <days>] [--include-failed]` | H | Remove ended runs and their snapshots older than the cut-off (default 30 days), hotfix baselines older than the newest two, and merges no installed hotfix was applied with. A snapshot referenced by an installed hotfix, anything of a pending run and, without `--include-failed`, anything of a run that failed with exit 4 are kept |
| `settings show` | R | Every setting |
| `settings set <key> <value>` | H | Change one setting; `""` clears it |
| `settings detect` | H | Find the installation, confirm each value, write `settings.json` |

`--plan` on `apply` and `rollback` shows the plan and exits 0 without changing anything. `--yes` skips the confirmations, the checksum question included.

## Global flags

Allowed before or after the command name.

| Flag | Meaning |
|---|---|
| `--home <dir>` | The home: settings, ledger, snapshots, runs and logs live here (default: `<installDir>/jrs-hotfix`, or `jrs-hotfix` beside the WAR for `--war`) |
| `--yes` | Answer yes to every confirmation. Implies `--non-interactive` |
| `--non-interactive` | Never prompt. Exit 2 where a confirmation would be needed. It does **not** confirm: pair it with `--yes` for unattended runs |
| `--no-color` | No ANSI colour. `NO_COLOR` is honoured too |
| `--ascii` | ASCII status words (`OK`, `FAIL`, `RETRY`, `UNDO`, `SKIP`) instead of glyphs; the default falls back to them when the output encoding cannot carry the glyphs |
| `--no-pager` | Print long text (`--docs`) at once instead of a screen at a time |
| `--docs` | Print the documentation page and exit |
| `-h`, `--help` / `-V`, `--version` | Usage / version |

## Environment variables

| Variable | Use |
|---|---|
| `JRS_HOTFIX_HOME` | The home directory, when `--home` is not given |
| `COLUMNS` | Output width (default 80) |
| `NO_COLOR` | Disable colour |

The service scripts jrs-hotfix runs (`ctlscript`, `catalina`) receive the ordinary environment; jrs-hotfix sets nothing for them.

## Exit codes

| Code | Meaning |
|:---:|---|
| **0** | Success |
| **1** | Usage error |
| **2** | Precheck or `verify` failed, or a merge waits for you. **Nothing mutated** |
| **3** | Run failed and was rolled back cleanly |
| **4** | Run failed; rollback incomplete. The message names the files and the snapshot |
| **5** | Cancelled (Ctrl-C) |
| **6** | Unsupported input: not an official package, not a supported installation |
| **8** | A previous run needs recovery first (`runs resume` or `runs rollback`) |
| **9** | Another jrs-hotfix process holds the run lock |

There is no 7: jrs-hotfix has no signed bundle format. The checksum of an official package is confirmed by you, and that answer is journaled.

What to do for each code: [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting#exit-codes).
