# Diagnostics and Troubleshooting

Every run ends with an outcome (step, cause, affected paths, snapshot, next action) and an exit code. Every failure message says what happened and the one thing to do next. Start here.

## Read-only tools

| Command | Use it to |
|---|---|
| `jrs-hotfix verify <package.zip>` | See what a package would do here and why it would be refused, before any outage |
| `jrs-hotfix list` | See the build the webapp states about itself and every ledger entry with its state |
| `jrs-hotfix settings show` | See the settings: install and Tomcat directories, webapp, service, probe URL |
| `jrs-hotfix scan` | See what the site changed in the webapp, given a baseline |
| `jrs-hotfix merge status <mergeId>` | See which files of a prepared merge still wait for you |
| `jrs-hotfix runs list` | See every run and how it ended. `PENDING` means it needs recovery |
| `jrs-hotfix runs show <id>` | See the run's record, every step transition and the stored plan's steps: exactly where it stopped |

The run's own log is `runs/<runId>/run.log` in the home, one line per event, redacted; it is complete up to the last event even after a crash.

## Exit codes

| Code | Meaning | What to do |
|:---:|---|---|
| **0** | Done | — |
| **1** | Usage error | Check the command with `--help` |
| **2** | A check failed before anything changed (preflight, `verify`, a merge that waits for you, a non-interactive run without `--yes`) | Read the message, fix it, run again |
| **3** | A step failed and everything was put back | Fix the cause and run again |
| **4** | A step failed and rollback is incomplete | Follow the message's next action. See [below](#exit-4-rollback-incomplete) |
| **5** | Cancelled with Ctrl-C, and put back | — |
| **6** | Not an official package, or not a supported installation | Nothing changed. See [[Compatibility]] |
| **8** | An earlier run was interrupted | `jrs-hotfix runs resume <id>` or `jrs-hotfix runs rollback <id>`; the message names both |
| **9** | Another jrs-hotfix run holds the lock | Wait for it. The lock is an OS file lock: if its pid is dead, the OS has released it, so retry |

## Recovery

### Exit 8: interrupted run

```bash
jrs-hotfix runs list                  # the pending run
jrs-hotfix runs show <id>             # last transition RUNNING = died mid-step; FAILED = died before compensating
jrs-hotfix runs resume <id>           # re-check and re-run the interrupted step, then continue
jrs-hotfix runs rollback <id>         # compensate it and every succeeded step, newest first
```

The menu says so first and its entry 7 offers both. Choose `rollback` when the interrupted step's precheck fails, when you have changed your mind, or when the package is no longer where it was. A resume of a baseline-aware apply uses the same merged files; a run interrupted while the service was down leaves `runs/<runId>/stop-service.stopped` behind, and the resume or rollback starts the service again.

A run interrupted at an installation outside the default paths is found again through the home jrs-hotfix remembers it used last; if that is gone too, pass `--home <installDir>/jrs-hotfix` (or set `JRS_HOTFIX_HOME`).

### Exit 4: rollback incomplete

1. Run `jrs-hotfix runs show <id>` to find the step that is `ROLLBACK_FAILED` and the steps never compensated; the message names the files and the snapshot.
2. Restore by hand from `snapshots/<runId>/snapshot/payload/…` (the files at their relative paths; `manifest.json` has their hashes) or, after a rollback, from `snapshots/<rollbackRunId>/pre-rollback-<id>/`. Start or stop the service by hand.
3. Run `jrs-hotfix verify <package.zip>` and `jrs-hotfix list` before running anything else.

The snapshot of a run that failed with exit 4 is never pruned unless you pass `runs prune --include-failed`.

## Common errors

| You see | Cause | Fix |
|---|---|---|
| `no settings found` | No `settings.json` in the home for this installation | `jrs-hotfix settings detect`, or `jrs-hotfix` for the menu; `--home <dir>` if the home is elsewhere |
| `… is not an official Jaspersoft hotfix package (readme.txt beside jasperserver[-pro].zip, js-install.zip …)` (exit 6) | Not the ZIP as Support published it: unpacked, repacked, or another file | Download the package again and pass it as it is |
| `checksum not confirmed; nothing has changed` (exit 2) | You answered no, or the run was non-interactive without `--yes` | Compare with the portal and answer yes, or pass `--yes` after checking it yourself |
| `<id> is already installed` (exit 2) | The ledger has an `INSTALLED` entry for this package | Nothing to do; `rollback <id>` takes it out |
| `… is already on this server (the webapp states build …) but the ledger does not list it as installed` (exit 2) | The webapp states this package's build, or every file is in place, and no entry says so: it was applied by hand or by another tool | `jrs-hotfix record <package.zip>` |
| `… older than … which the ledger lists as installed: the webapp was replaced under the ledger (redeployed from a WAR?)` (exit 2) | The webapp states an older build than the newest `INSTALLED` entry | If the webapp is right, `jrs-hotfix forget <id>` for that entry and every later one; if the ledger is right, put the webapp back |
| `… was applied outside jrs-hotfix: the ledger has no entry for it` (a warning) | The webapp states a newer build than every entry | Record that package (`record`) so the ledger and the superseded-library rule know its files; required before a merge |
| `… is a web fragment named log4j and the package brings …: Tomcat refuses to deploy a webapp with two fragments of one name` (exit 2) | An older library an earlier hotfix left behind, known to nothing, would sit beside the new one | `jrs-hotfix record` or `baseline add` that earlier hotfix's package, and the jar is deleted as superseded; if it is the site's own, remove it by hand |
| `there is no baseline for …` / `… and there is no baseline for that build` (exit 2) | Baselines exist but none describes the build the webapp states (a hotfix applied by hand whose package was never added) | `jrs-hotfix baseline add <that package.zip>`, or remove the baselines |
| `baseline … does not fit this installation: only N in 100 of its libraries are in WEB-INF/lib unchanged (x.jar absent, y.jar differs, …)` (exit 2) | Fewer than 95 in 100 of the baseline's jars are on disk unchanged. Dozens differing: the WAR is another cut or edition. One or two: the site removed or replaced them, which counts against the fit | Add the WAR this server was installed from (`baseline add`) or remove the wrong one (`baseline remove <id>`). The message names the first five differing jars (0.5.0) |
| `changed since the merge was prepared: …` (exit 2) | A file on the server was edited after `merge prepare` | `jrs-hotfix merge discard <mergeId>` and prepare again, or resolve the file again |
| `apply` refused while a file waits (exit 2) | A merge has a `REVIEW` or `CONFLICT` file | `merge status`, then `merge resolve … --merged \| --mine \| --theirs`, then `apply --merge <mergeId>` |
| `merge resolve --merged` refused | The text still holds a conflict marker, or the XML is not well-formed, defines a bean, filter, servlet or listener twice, or lost a bean the site added | Edit `merges/<mergeId>/files/<path>/merged` and resolve again, or take `--mine` or `--theirs` |
| `rollback of <id> is blocked by later hotfixes owning the same files: …` (exit 2) | Last in, first out | Roll those back first, or `--cascade` |
| a `RECORDED` entry cannot be rolled back | A hotfix applied by hand has no snapshot | Restore its files from your own backup; then `forget <id>` |
| `not enough free space on the volume of …` / `not enough free space for the snapshot` (exit 2) | The home's volume is full | `jrs-hotfix runs prune`, or move the home with `--home` / `JRS_HOTFIX_HOME` to a bigger volume |
| `service did not stop within Ns` (`ctlscript`, `catalina`) | JRS leaves non-daemon threads, so the JVM outlives the script | Set `service.forceStopAfterSeconds` (for example `60`), or raise `service.stopTimeoutSeconds` |
| `still locked after the service stop: …` (exit 3) | Another process holds a file under `WEB-INF`; the message names the holder when the scan can see it, and says the scan was blind when it cannot | Stop that process (another Tomcat, an editor, an indexer) and run again |
| `sc.exe stop … Access is denied` | Not enough rights to control the service | Elevated prompt on Windows; root, sudo or the owning account on Linux |
| the wait step times out after the start | The server is slow to come up, or `baseUrl` is wrong | Check `<tomcatDir>/logs/catalina.out`; fix `baseUrl` with `settings set`. The files are in place; `list` shows the entry |
| `the run lock is held by run … (held by pid …)` (exit 9) | Another jrs-hotfix command is running | Wait for it |
| a pending run blocks every command (exit 8) | An earlier run was killed | `runs resume <id>` or `runs rollback <id>` |
| `More than one fragment with the name [log4j] was found` in `catalina.out` after an apply made by hand or by 0.3.0 | Two versions of `log4j-jakarta-web` under `WEB-INF/lib` | Remove the older jar; from 0.3.1 on, `apply` deletes it as superseded when the earlier hotfix is known, and refuses otherwise |

## Windows notes

- **Ctrl-C with `bin\jrs-hotfix.cmd`**: `cmd.exe` may ask `Terminate batch job (Y/N)?` after jrs-hotfix has already cancelled and exited 5; the run is finished either way. A scheduler that needs the exit code should run `runtime\bin\java.exe -jar lib\jrs-hotfix.jar …` directly.
- **Console tools and code pages**: `sc.exe` and `reg.exe` write the OEM console code page; jrs-hotfix asks `chcp` for it so a non-ASCII install path is read correctly.
- **A blind process scan**: when another account's Java process holds Tomcat's ports, the tool says the scan was blind rather than reporting no server. Run as the Tomcat account or elevated, or set `service.kind` to `windows-service`.

## Getting help

Open an [issue](https://github.com/robertgorsuch/jrs-hotfix/issues) with:

```bash
jrs-hotfix --version
jrs-hotfix runs show <id>          # the run's record, transitions and plan
```

and `runs/<runId>/run.log` and `runs/<runId>/plan.json` from the home (both redacted; review host names and paths before sharing), plus the package name and the lines of `<tomcatDir>/logs/catalina.out` around the start. Say which OS and service kind, and whether a baseline was in use.
