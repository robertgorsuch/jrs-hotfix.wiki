# Diagnostics and Troubleshooting

Every run ends with an outcome (step, cause, affected paths, snapshot, next action) and an exit code. Every failure message says what happened and the one thing to do next. Start here.

## Read-only tools

| Command | Use it to |
|---|---|
| `jrs-hotfix verify <package.zip>` | See what a package would do here and why it would be refused, before any outage |
| `jrs-hotfix list` | See the build the webapp states about itself, and what `rollback` would undo |
| `jrs-hotfix settings show` | See the settings: install and Tomcat directories, webapp, service, probe URL |
| `jrs-hotfix scan` | See what the site changed in the webapp and in `buildomatic/` and `samples/`, given a baseline |
| `jrs-hotfix compare <a> <b> [<c>]` | See what differs between two WARs, webapps, distributions or packages, or what two each changed from a third; exit 7 when they differ |
| `jrs-hotfix merge list` | See every prepared merge and its id |
| `jrs-hotfix merge status <mergeId>` | See which files of a prepared merge still wait for you |
| `jrs-hotfix runs list` | See every run and how it ended. `PENDING` means it needs recovery |
| `jrs-hotfix runs show <id>` | See the run's record, every step transition and the stored plan's steps: exactly where it stopped |

The run's own log is `runs/<runId>/run.log` in the home, one line per event, redacted; it is complete up to the last event even after a crash.

## Exit codes

| Code | Meaning | What to do |
|:---:|---|---|
| **0** | Done | — |
| **1** | Usage error | Check the command with `--help` |
| **2** | A check failed before anything changed (preflight, `verify`, a merge that waits for you, a confirmation needed without a terminal and without `--yes`, a rollback refused because files changed since the apply) | Read the message, fix it, run again |
| **3** | A step failed and everything was put back | Fix the cause and run again |
| **4** | A step failed and rollback is incomplete | Follow the message's next action. See [below](#exit-4-rollback-incomplete) |
| **5** | Cancelled with Ctrl-C, and put back | — |
| **6** | Not an official package, or not a supported installation | Nothing changed. See [[Compatibility]] |
| **7** | `compare` only: the inputs differ, or a three-way comparison has conflicts | Read the report; it is a finding, not a failure. A script that runs `compare` should treat 7 as "different", not as an error |
| **8** | An earlier run was interrupted | `jrs-hotfix runs resume <id>`, `jrs-hotfix runs undo <id>`, or `jrs-hotfix runs abandon <id>` to close it as it is; the message names all three |
| **9** | Another jrs-hotfix run holds the lock | Wait for it. The lock is an OS file lock: if its pid is dead, the OS has released it, so retry |

## Recovery

### Exit 8: interrupted run

```bash
jrs-hotfix runs list                  # the pending run
jrs-hotfix runs show <id>             # last transition RUNNING = died mid-step; FAILED = died before compensating
jrs-hotfix runs resume <id>           # re-check and re-run the interrupted step, then continue
jrs-hotfix runs undo <id>             # compensate it and every succeeded step, newest first
jrs-hotfix runs abandon <id>          # close it as it is, changing nothing (0.9.0)
```

`runs undo` undoes an interrupted run, not a hotfix; before 0.6 it was named `runs rollback`, which still works. The menu says so first and its entry 6 offers all three. Choose `runs undo` when the interrupted step's precheck fails, when you have changed your mind, or when the package is no longer where it was. A resume of a baseline-aware apply uses the same merged files; a run interrupted while the service was down leaves `runs/<runId>/stop-service.stopped` behind, and the resume or undo starts the service again.

**Closing a run as it is (0.9.0).** When the server has been put right another way, by a restore from a backup or a redeploy, or when neither resuming nor undoing can work any more, `runs abandon <id>` (the menu's "Close job") ends the run without touching anything. It shows the steps the run completed and those it did not, says so when the run stopped the service and never started it again (start it yourself, then), and asks. The files stay as they are; the run's snapshot stays in its directory for restoring files by hand until `runs prune --include-failed`; the undo of the apply before it is untouched, and a later `rollback` refuses files that changed since. `runs list` shows the run as `ABANDONED`.

A run interrupted at an installation outside the default paths is found again through the home jrs-hotfix remembers it used last; if that is gone too, pass `--home <installDir>/jrs-hotfix` (or set `JRS_HOTFIX_HOME`).

### Exit 4: rollback incomplete

1. Run `jrs-hotfix runs show <id>` to find the step that is `ROLLBACK_FAILED` and the steps never compensated; the message names the files and the snapshot.
2. Restore by hand from the run's snapshot, `runs/<runId>/snapshot/payload/…` (the files at their relative paths; `manifest.json` has their hashes) or, after a rollback, `runs/<runId>/pre-rollback-<id>/payload/…`. On a build host the earlier WAR is `runs/<runId>/snapshot/war/jasperserver-pro.war` (with `war.json` holding its hash and the hotfixed one's); the message names the move to make. Start or stop the service by hand.
3. Run `jrs-hotfix verify <package.zip>` and `jrs-hotfix list` before running anything else.

Every other run's snapshot goes when the run ends; the snapshot of a run that failed with exit 4 stays in its run directory and is never pruned unless you pass `runs prune --include-failed`.

## Common errors

| You see | Cause | Fix |
|---|---|---|
| `no settings found` | No `settings.json` in the home for this installation | `jrs-hotfix settings detect`, or `jrs-hotfix` for the menu; `--home <dir>` if the home is elsewhere |
| `… is not an official Jaspersoft hotfix package (readme.txt beside jasperserver[-pro].zip, js-install.zip …)` (exit 6) | Not the ZIP as Support published it: unpacked, repacked, or another file | Download the package again and pass it as it is |
| `checksum not confirmed; nothing has changed` (exit 2) | You answered no, or there was no terminal and no `--yes` | Compare with the portal and answer yes, or pass `--yes` after checking it yourself |
| `<id> is already installed (the webapp states build …)` (exit 2) | The webapp states this package's build, whoever applied it | Nothing to do. If jrs-hotfix applied it last, `rollback` takes it out |
| `… is already on this server: every file of the package is in place …` (exit 2) | The webapp states no build, and every file of the package is in place with nothing left to delete | Nothing to do: the outage would change nothing |
| `the webapp states build …, newer than this package's …: applying it would take the server back (answer y at a terminal, or pass --allow-older, to apply it anyway)` (exit 2) | The package is older than what is on the server | To go back, `rollback` if the newer hotfix is the latest apply: it restores the files exactly. Otherwise, from 0.8.0, apply the older package anyway: answer `y` when `apply` asks at a terminal, or pass `--allow-older`. It replaces the files the package ships, but files only the newer build has stay, and a library the newer build brought may stay beside the package's older one; the plan says so. Before 0.8.0: restore from a backup |
| `N file(s) changed since <id> was applied: …` (exit 2, `rollback`) | The server changed after the hotfix was applied: a redeploy, a file edited by hand, a deleted file back. On a build host the WAR is checked too: `…jasperserver-pro.war is <hash>` means the WAR was replaced or rebuilt since the apply | Nothing was stopped or changed. The files the hotfix replaced are in `undo/payload/` in the home (on a build host the earlier WAR in `undo/war/`), for putting things back by hand |
| `there is nothing to undo` (exit 2, `rollback`) | No hotfix has been applied with jrs-hotfix since the last rollback, or ever in this home | `jrs-hotfix list` shows the build this server states. One level of undo only: an older hotfix is a backup's job |
| `… is a web fragment named log4j and the package brings …: Tomcat refuses to deploy a webapp with two fragments of one name` (exit 2) | An older library an earlier hotfix left behind (two or more back, or applied by hand), known to no baseline and not in the latest apply's undo record, would sit beside the new one | `jrs-hotfix baseline add` that earlier hotfix's package, and the jar is deleted as superseded; if it is the site's own, remove it by hand |
| `there is no baseline for …` / `… and there is no baseline for that build` (exit 2) | Baselines exist but none describes the build the webapp states (a hotfix applied by hand whose package was never added); or, for a WAR, its own home beside it has none yet | `jrs-hotfix baseline add <that package.zip>`, or remove the baselines. For a WAR, copy the server's: `jrs-hotfix baseline import <the server's home> --home <the WAR's home>` (0.9.0); the menu's entry 8 offers it |
| `baseline … does not fit this installation: only N in 100 of its libraries are in WEB-INF/lib unchanged (x.jar absent, y.jar differs, …)` (exit 2) | Fewer than 95 in 100 of the baseline's jars are on disk unchanged. Dozens differing: the WAR is another cut or edition. One or two: the site removed or replaced them, which counts against the fit | Add the WAR this server was installed from (`baseline add`) or remove the wrong one (`baseline remove <id>`). The message names the first five differing jars (0.5.0) |
| `N file(s) of the package under the installation (buildomatic, samples) are replaced without being compared: the baseline knows the webapp only` (a warning in the plan), or `installation: not compared` in `scan` | The release baseline is the WAR alone, or was written before 0.7, so it has no installation area | `jrs-hotfix baseline add <the vendor's distribution ZIP or directory>`; the next merge keeps what the site changed there too |
| `<home> is the home of <installDir>, not one for WARs` (exit 2, `apply --war … --install-out`) | The home given (or found) is a server's or a build host's, whose undo the installation tree's would replace | Pass `--home` with a directory of its own for this WAR, or leave `--home` out |
| `--generic is for a WAR target: it needs --war and --out` / `--install-out is for a WAR target: it needs --war and --out` (exit 1) | The option was given to an apply on a server or a build host, whose configuration and installation tree are its own | Drop the option, or add `--war` and `--out` |
| `--generic takes the vendor's copies of the installer-written files from the release baseline, and …` (exit 2) | `--generic` with no release baseline that fits | `jrs-hotfix baseline add` the release's WAR or distribution in the WAR's home |
| `--generic needs the vendor's copy of <path>, and the baseline keeps only its hash` (exit 2) | The baseline knows the file but kept no content of it | Add the vendor's WAR again with `jrs-hotfix baseline add` |
| `these settings name no server and <dist>/jasperserver-pro.war does not exist` (exit 2) | Build-host settings (`service.kind` `none`), and the distribution's WAR is gone or was moved | For a WAR, pass `--war` and `--out`; for a build host, run `jrs-hotfix settings detect` in the distribution's directory |
| `settings exist already in <home>` (exit 2, `settings detect`) | Settings are there already, and you answered no to replacing them, or there was no terminal to ask; since 1.0.0 also settings written there by another process while detect ran | Pass `--yes` to replace them, or change one with `jrs-hotfix settings set` |
| `the jrs-hotfix home <path> is not a folder` (exit 2, 1.0.0) | The home is a file, a dangling symbolic link, or not a folder some other way. Most often: no settings and no `--home`, run from the distribution's `bin`, where `jrs-hotfix` is the launcher. The remediation names the cause: your `--home`/`JRS_HOTFIX_HOME`, the `./jrs-hotfix` fallback, or the home beside a `--war` input | Pass `--home <installDir>/jrs-hotfix` or set `JRS_HOTFIX_HOME`, run from another folder, or, beside a WAR, pass `--home` with a folder. `settings detect` needs none of this since 1.0.0. 0.9 failed here with `unexpected IllegalStateException`, exit 4, having changed nothing |
| `cannot take the run lock in <home>: …` (exit 2, 1.0.0) | The run lock could not be created: a path below a file, no rights, a full disk | Point `--home` (or `JRS_HOTFIX_HOME`) at a folder jrs-hotfix can create and write |
| `<input> cannot be compared: it is neither a WAR, a distribution nor an official hotfix package` (exit 6, `compare`), or `… it holds neither WEB-INF nor buildomatic or samples` for a directory | The input is not a JasperReports Server webapp, distribution or package | Name a WAR, a webapp directory, a distribution (its ZIP or directory), an official hotfix package, or `server` |
| `there are no settings, so there is no server to compare` (exit 2, `compare … server`) | `server` was named and the home has no settings | `jrs-hotfix settings detect`, or name a WAR or a directory instead |
| `--out writes a three-way result: it needs three inputs` (exit 1), `<dir> exists and is not empty` (exit 2) | `compare --out` with two inputs, or into a directory that holds files | Give three inputs, and name a new or empty directory |
| `changed since the merge was prepared: …` (exit 2) | A file on the server was edited after `merge prepare` | `jrs-hotfix merge discard <mergeId>` and prepare again, or resolve the file again |
| `apply` refused while a file waits (exit 2) | A merge has a `REVIEW` or `CONFLICT` file | `merge status`, then `merge resolve … --merged \| --mine \| --theirs`, then `apply --merge <mergeId>` |
| `merge resolve --merged` refused | The text still holds a conflict marker, or the XML is not well-formed, defines a bean, filter, servlet or listener twice, or lost a bean the site added | Edit `merges/<mergeId>/files/<path>/merged` and resolve again, or take `--mine` or `--theirs` |
| `this rollback was started by jrs-hotfix 0.5 or earlier` (exit 2), or a 0.5 apply that reached its last step | An interrupted 0.5 job that 0.6 cannot finish | Finish or undo it with 0.5 (`runs resume` or `runs rollback`), then use 0.6. See [Upgrading from 0.5](Compatibility#upgrading-from-05) |
| exit 1 on `record`, `forget`, `rollback <id>`, `rollback --cascade`, `scan --package` or `merge status` with no id | Removed or changed in 0.6.0 | See the table in [Upgrading from 0.5](Compatibility#upgrading-from-05) |
| `not enough free space on the volume of …` / `not enough free space for the snapshot` (exit 2) | The home's volume is full. On a build host whose home is on another volume than the distribution, the replaced WAR needs room there too (`the replaced WAR` in the message) | `jrs-hotfix runs prune`, or move the home with `--home` / `JRS_HOTFIX_HOME` to a bigger volume |
| `service did not stop within Ns` (`ctlscript`, `catalina`) | JRS leaves non-daemon threads, so the JVM outlives the script | Set `service.forceStopAfterSeconds` (for example `60`), or raise `service.stopTimeoutSeconds` |
| `still locked after the service stop: …` (exit 3) | Another process holds a file under `WEB-INF`; the message names the holder when the scan can see it, and says the scan was blind when it cannot | Stop that process (another Tomcat, an editor, an indexer) and run again |
| `sc.exe stop … Access is denied` | Not enough rights to control the service | Elevated prompt on Windows; root, sudo or the owning account on Linux |
| the wait step times out after the start | The server is slow to come up, or `baseUrl` is wrong | Check `<tomcatDir>/logs/catalina.out`; fix `baseUrl` with `settings set`. The files are in place; `list` shows the build |
| `the run lock is held by run … (held by pid …)` (exit 9) | Another jrs-hotfix command is running | Wait for it |
| a pending run blocks every command (exit 8) | An earlier run was killed | `runs resume <id>`, `runs undo <id>`, or `runs abandon <id>` |
| `More than one fragment with the name [log4j] was found` in `catalina.out` after an apply made by hand or by 0.3.0 | Two versions of `log4j-jakarta-web` under `WEB-INF/lib` | Remove the older jar; from 0.3.1 on, `apply` deletes it as superseded when the earlier hotfix is known, and refuses otherwise |

## Windows notes

- **Ctrl-C with `bin\jrs-hotfix.cmd`**: `cmd.exe` may ask `Terminate batch job (Y/N)?` after jrs-hotfix has already cancelled and exited 5; the run is finished either way. A scheduler that needs the exit code should run `runtime\bin\java.exe -jar lib\jrs-hotfix.jar …` directly.
- **Console tools and code pages**: `sc.exe` and `reg.exe` write the OEM console code page; jrs-hotfix asks `chcp` for it so a non-ASCII install path is read correctly.
- **Directory flushes**: Windows cannot open a directory to flush it, so jrs-hotfix does not try; its file systems journal the change themselves. `run.log` says so once per run (1.0.0); 0.9 logged an `AccessDeniedException` for every directory, at DEBUG, and nothing had failed.
- **A blind process scan**: when another account's Java process holds Tomcat's ports, the tool says the scan was blind rather than reporting no server. Run as the Tomcat account or elevated, or set `service.kind` to `windows-service`.

## Getting help

Open an [issue](https://github.com/robertgorsuch/jrs-hotfix/issues) with:

```bash
jrs-hotfix --version
jrs-hotfix runs show <id>          # the run's record, transitions and plan
```

and `runs/<runId>/run.log` and `runs/<runId>/plan.json` from the home (both redacted; review host names and paths before sharing), plus the package name and the lines of `<tomcatDir>/logs/catalina.out` around the start. Say which OS and service kind (`none` for a build host or a WAR), and whether a baseline was in use and whether it was made from the distribution or the WAR alone.
