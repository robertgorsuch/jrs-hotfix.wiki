# CLI Command Reference

One line per command. `jrs-hotfix <command> --help` prints the options and a worked example of each; `jrs-hotfix --docs` prints the documentation page that ships in the jar.

## Help, offline

| Command | Prints |
|---|---|
| `jrs-hotfix --help`, `jrs-hotfix <command> --help` | Usage synopsis, the options and an example |
| `jrs-hotfix --docs` | The documentation page (pipe it to `less` or `more` for a screen at a time) |
| `jrs-hotfix --version` | The version |

Output wraps at 80 columns unless `COLUMNS` is exported. None of these read the settings or the server.

## Guided mode

`jrs-hotfix` on its own, in a terminal, opens a menu that reaches every command (0.8.0, with the additions of 0.9.0 and 0.9.1; 0.7 had entries 1 to 7):

| Entry | Runs |
|---|---|
| 1) Apply a hotfix | `apply <zip>`. Says what the two choices most people leave alone are, and asks only if you want to change them: keep the older library versions instead of deleting them (`--keep-superseded`), and what to do with a setting both the site and the hotfix changed (`--on-conflict`, a numbered choice since 0.9.0). If the apply stops on a merge that waits, the menu takes you through it (below) |
| 2) Undo the latest hotfix | `rollback` |
| 3) Verify a hotfix package | `verify <zip>` |
| 4) Check the server for customizations | `scan`; with no baseline that fits, it asks for one (`baseline add`, the vendor's distribution ZIP recommended) and scans again |
| 5) Show the installed build | `list` |
| 6) Recent runs and recovery | `runs list`; for an interrupted run, finish it (`runs resume`), undo it (`runs undo`), or close it and keep the server as it is (`runs abandon`, 0.9.0), and `runs show`; when nothing is pending, `runs show` and `runs prune` |
| 7) Settings | `settings show`, `set`, `detect` |
| 8) Hotfix a WAR or webapp directory | `apply --war --out` (asks about `--generic`, `--install-out` and the apply options), `verify --war`, `scan --war`, "Its merges" (the merges in the WAR's own home, prepared with `merge prepare --war`) and "Its baselines" (0.9.0). When the WAR's home has no baseline and the server's has, it first offers to copy them (`baseline import`, 0.9.0). A hotfix that stops on a merge that waits is followed through in the WAR's home (0.9.1, below) |
| 9) Compare WARs, webapps, distributions or packages | `compare <a> <b> [<c>]`, with `--show <path>` for one file, or `--out <dir>` for three inputs |
| 10) Merges | `merge list`, then `status`, `show`, decide one file, `prepare` (asks for `--on-conflict`) or `discard` |
| 11) Baselines | `baseline list`, then `add` or `remove` (for the server's home; a WAR's are under entry 8) |

The first run detects the installation and asks you to confirm it before the menu is shown. Each entry asks its questions, prints the command line it is about to run and runs that ordinary command, with the same plan, confirmation, run lock and exit code. Path prompts tab-complete. The commands of entry 8 get the options you started the menu with, not the server's home, so their home is the one the command line would use: `--home` if given, else `jrs-hotfix` beside the input.

**A merge that waits.** When entry 1's apply stops (exit 2) because files of its merge wait for a decision, the menu finds that merge (prepared from exactly that package, by its SHA-256), lists the files, and takes each in turn: show what changed (`merge show`), take the merged file, keep the server's file, take the hotfix's, or install a file you merged yourself (`merge resolve --merged <file>`). A decision that is refused, such as a merged file that fails its checks, is asked again; Enter stops and keeps the decisions so far, and entry 10 continues them. Once every file is decided, the menu runs `apply <zip> --merge <id>` again, with `--keep-superseded` if you gave it. Entry 10 decides one file the same way.

**For a WAR (0.9.1).** When entry 8's "Hotfix it into a new WAR" stops the same way, the menu does the same in the **WAR's own home**, the one `apply --war` uses: `--home` if given, else `JRS_HOTFIX_HOME`, else `jrs-hotfix` beside the WAR. Once every file is decided it offers to run `apply <zip> --war <in> --out <out> --merge <id>` again, with the same `--generic`, `--install-out` and `--keep-superseded`. Enter stops and keeps the decisions; entry 8's "Its merges" continues them. Before 0.9.1 the menu only pointed at "Its merges".

When a run is pending, the menu says so first and entry 6 offers `runs resume`, `runs undo` and `runs abandon`; every entry that would change the server or its home refuses and points at entry 6, and the entries that only read stay available. The WAR entries work in the WAR's own home, so a run interrupted on the server does not hold them up (0.9.0); one interrupted in the WAR's home is refused by the command, with exit 8. Without a terminal, `jrs-hotfix` alone prints usage and exits 1. (0.5 had an eighth entry, "Record a hotfix applied by hand", between the installed build and recovery; it went with the ledger in 0.6.)

## Commands

Key: **R** = read-only · **M** = mutating (plan, confirmation, run lock, journal, snapshot, rollback; see [Operations and Workflows](Operations-and-Workflows#how-a-mutating-run-works)) · **H** = writes the home only (no run, nothing on the server)

### Hotfixes

| Command | | Purpose |
|---|---|---|
| `verify <package.zip> [--war <file.war \| dir>]` | R | Read the package and the server (or the WAR or webapp directory); say whether it applies here (release, edition, the build the webapp states), what it would replace, add, delete and merge, and print the readme's manual steps. With a baseline that fits, also where the package meets the site's changes (`against this site (N files under the webapp)`, with `, M under the installation` when the baseline has that area, then a table). Changes nothing |
| `apply <package.zip> [--merge <mergeId>] [--on-conflict ask\|mine\|theirs\|fail] [--keep-superseded] [--allow-older] [--plan] [--yes]` | M | Print the SHA-256 and ask whether it matches the support portal, then preflight, snapshot, stage, stop, swap, clear the JSP cache, start, wait, keep the undo. Refused (exit 2) when the webapp states the package's build. A package older than the build the webapp states is refused too, unless the operator allows it: at a terminal `apply` asks "Apply this older package anyway? [y/N]", and `--allow-older` gives the leave in a script; `--yes` does not (0.8.0). With a baseline that fits, a merge is prepared first (or `--merge` names one prepared earlier). `--keep-superseded` leaves older libraries the package brings again. On a build host (`service.kind` `none`): the WAR hotfixed in place and `buildomatic`/`samples` swapped, with no service steps (0.7.0) |
| `apply <package.zip> --war <in.war \| dir> --out <out.war> [--install-out <dir>] [--merge <mergeId>] [--generic]` | H | Make a hotfixed WAR from a WAR, or from a deployed or exploded webapp directory (0.7.0), which is never written; touches no server and leaves the home's undo alone. The output is the one file written outside the home (0.4.0; 0.3.x also wrote a `.jrs-hotfix.json` record beside it, which nothing read). `--generic` writes the vendor's `META-INF/context.xml`, `*-jdbc.xml` and installer-written settings instead of the site's; it needs a release baseline (0.7.0). `--install-out <dir>` also applies the package's `buildomatic` and `samples` files to that tree after a snapshot, with an undo in the home; refused (exit 2) in a home that is a server's or a build host's (0.7.0; **M** for that tree) |
| `rollback [--plan] [--yes]` | M | Undo the latest apply from `undo/`: replaced files come back, added files go, deleted files return; on a build host the WAR too, with no service to stop; in a home of `--install-out`, the installation tree. Takes no id. Refused (exit 2) when there is nothing to undo, or when any file changed since the apply, naming the files |
| `list` | R | `on this server: <release> <edition>, build <b>`, then `can be undone:  <id>, applied <time> by run <runId>`, or `can be undone:  nothing` |

`record <package.zip>`, `forget <id>`, `rollback <id>` and `rollback --cascade` were removed in 0.6.0; a script that passes them gets exit 1. See [Upgrading from 0.5](Compatibility#upgrading-from-05).

### Customized servers

| Command | | Purpose |
|---|---|---|
| `baseline list` | R | The baselines in the home, with the build each describes |
| `baseline add <war \| dir \| package.zip>` | H | Keep the vendor's files as a baseline: the vendor's distribution (its ZIP or directory), which gives the webapp and `buildomatic/` and `samples/` (0.7.0); the release's WAR (or the directory that holds it, or an unpacked copy), which gives the webapp only; or a hotfix package that is on the server. A hash of every file, and the content of the mergeable ones |
| `baseline import <home>` | H | Copy into this home every baseline the other home holds and this one does not, such as the server's into a WAR's own home (0.9.0). Each is built aside and renamed into place; one already here is left. Only reads the other home |
| `baseline remove <id>` | H | Remove one baseline |
| `scan [--war <file.war \| dir>]` | R | Compare every file of the webapp (or of a WAR or webapp directory) with the baseline: `vanilla` or `customized: N changed, M added, K removed`, each file with its class; then the installation (`buildomatic`, `samples`) as a second section when the baseline has it (0.7.0). What a package would meet is `verify <package.zip>`'s job (before 0.6, `scan --package`) |
| `merge prepare <package.zip> [--on-conflict <rule>] [--war <file.war \| dir>]` | H | Decide every file the package ships, under the webapp and, with a distribution baseline, under the installation, against the baseline and the site's copy ahead of the outage; write the workspace `merges/<mergeId>/` |
| `merge list` | R | Every merge in the home |
| `merge status <mergeId>` | R | Every file of a merge and its state; exit 0 when none waits for you. The merge id is required (0.6.0) |
| `merge show <mergeId> <path>` | R | What the site changed and what the hotfix changed in one file |
| `merge resolve <mergeId> <path> --merged [<file>] \| --mine \| --theirs` | H | Install the merged text (the workspace's `merged` file, or `<file>`), keep the server's file, or take the hotfix's. A merged XML file is checked before it is accepted |
| `merge discard <mergeId>` | H | Remove one merge and its workspace |

### Comparing

| Command | | Purpose |
|---|---|---|
| `compare <a> <b> [<c>] [--out <dir>] [--show <path>]` | R | Compare two WARs, webapp directories, distributions (ZIP or directory) or official hotfix packages, or `server` for this home's server; with three, base, mine and theirs, say what the second and the third each changed from the first and merge it as `merge` does. `--out <dir>` (three inputs only) writes the merged result into a new or empty directory; `--show <path>` prints one file's differences. Needs no settings unless an input is `server`. Exit 0 the same, **7** different or conflicts (0.7.0) |

### Runs and settings

| Command | | Purpose |
|---|---|---|
| `runs list` | R | Every run, newest first, and how it ended. `PENDING` means it needs recovery |
| `runs show <id>` | R | The run's record, every step transition and the stored plan's steps: exactly where it stopped |
| `runs resume <id>` | M | Continue an interrupted run from the step it stopped at |
| `runs undo <id>` | M | Undo an interrupted run: compensate every step it completed, newest first. It undoes a run, not a hotfix. Named `runs rollback <id>` before 0.6; the old name still works, unlisted |
| `runs abandon <id>` | H | Close an interrupted run without finishing or undoing it, for a server put right another way (0.9.0). Shows the steps it completed and those it did not, warns when the service was left stopped, and asks (or `--yes`). Records the run as ended and changes nothing else: the files stay as they are, the snapshot stays until `runs prune --include-failed`. Shown as `ABANDONED` |
| `runs prune [--older-than <days>] [--include-failed]` | H | Remove ended runs older than the cut-off (default 30 days), hotfix baselines older than the newest two, and merges other than the one the latest apply was made with. The undo of the latest apply, anything of a pending run and, without `--include-failed`, anything of a run that failed with exit 4 (its snapshot among them) are kept |
| `settings show` | R | Every setting |
| `settings set <key> <value>` | H | Change one setting; `""` clears it |
| `settings detect` | H | Find the installation, confirm each value, write `settings.json`. Run in an unpacked distribution (`buildomatic/` and `jasperserver-pro.war`, no `webapps/`), it writes a build host's settings, `service.kind` `none` (0.7.0). Without `--home` the settings go to `<installDir>/jrs-hotfix`, under that home's own run lock (1.0.0): exit 9 or 8 there, and settings that appeared there meanwhile are replaced only with `--yes`. With no settings anywhere it works from any folder, the distribution's `bin` among them, and creates nothing in it |

`--plan` on `apply` and `rollback` shows the plan and exits 0 without changing anything. `--yes` answers the confirmations, the checksum question included.

## Global flags

Allowed before or after the command name.

| Flag | Meaning |
|---|---|
| `--home <dir>` | The home: settings, the undo, runs, baselines, merges and logs live here (default: `<installDir>/jrs-hotfix`, `<distribution>/jrs-hotfix` on a build host, or for `--war` `jrs-hotfix` beside the WAR, beside Tomcat's `webapps/` for a deployed webapp) |
| `--yes` | Answer yes to every confirmation, for unattended runs. Nothing prompts |
| `--no-color` | No ANSI colour. `NO_COLOR` is honoured too |
| `--docs` | Print the documentation page and exit |
| `-h`, `--help` / `-V`, `--version` | Usage / version |

Without a terminal jrs-hotfix never prompts: a confirmation that `--yes` did not give fails closed with exit 2. `--non-interactive`, which forced that at a terminal, is no longer listed from 0.6.0 but is still accepted, so scripts that pass it keep working.

The status words are glyphs (`✔ ✖ ↻ ↩`) when the output encoding can carry them and the ASCII words (`OK`, `FAIL`, `RETRY`, `UNDO`, `SKIP`) otherwise, chosen automatically. Until 0.3.1 there were also `--ascii`, `--no-pager` (with a built-in pager for `--docs`) and `merge edit` with the setting `merge.tool`; 0.4.0 dropped them, and a script that passes the flags must drop them too.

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
| **7** | `compare` only: the inputs differ, or a three-way comparison has conflicts. A warning, not a failure (0.7.0) |
| **8** | A previous run needs recovery first (`runs resume`, `runs undo` or `runs abandon`) |
| **9** | Another jrs-hotfix process holds the run lock |

Before 0.7.0 there was no 7; no other command returns it. jrs-hotfix has no signed bundle format: the checksum of an official package is confirmed by you, and that answer is journaled.

What to do for each code: [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting#exit-codes).
