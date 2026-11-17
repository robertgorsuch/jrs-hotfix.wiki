# Compatibility

What jrs-hotfix supports, and what it refuses before anything changes.

## JasperReports Server

| | Supported | Notes |
|---|---|---|
| Release | 10.x | The release is read from the `jasperserver-*-<version>.jar` names under `WEB-INF/lib`. A package for another release than the server is refused with exit 2 (`the package is for release X but … is Y`); a WAR or baseline that is not a 10.x webapp is refused with exit 6 |
| Edition | Commercial (`jasperserver-pro`) | The Community edition is out of scope (decided 2026-09-30): its build file `jasperserver.properties` is not read, it is not tested, and a package for one edition is refused on the other with exit 2 |
| Application server | Apache Tomcat | Detection knows Tomcat's layout only: `<installDir>/apache-tomcat` with `webapps/<webappName>`, `conf/server.xml` for the port and `work/Catalina/localhost/<webappName>` for the JSP cache. JBoss EAP, WildFly and containers are not supported. A build host needs no application server (below) |
| Hotfix packages | Official Jaspersoft cumulative packages | The ZIP as Support publishes it: `readme.txt` plus one or both of `jasperserver-pro.zip` and `js-install.zip`, or the same unpacked. Anything else is refused with exit 6. There is no bundle format of jrs-hotfix's own |

The tool was gated live on JasperReports Server 10.0.0 PRO with the cumulative packages of 2026-04-28 and 2026-07-30, on a Windows service and on a Linux script install. The installation area's site and generated files were measured on the 10.0.0 installer's own buildomatic ([design, Open points](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-targets.md#open-points)).

## Targets

| Target | Webapp | Installation (`buildomatic/`, `samples/`) | Service | Undo |
|---|---|---|---|---|
| Server | the deployed webapp | the installation directory | stopped and started | yes |
| WAR to WAR (`--war <in.war>`) | an unpacked copy of the WAR | none, or the tree `--install-out` names (0.7.0) | none | none for the WAR; the `--install-out` tree has one |
| Webapp to WAR (`--war <dir>`, 0.7.0) | the deployed or exploded directory, read only | as WAR to WAR | none | as WAR to WAR |
| Build host (0.7.0) | the distribution's `jasperserver-pro.war`, in place | the distribution's `buildomatic/` and `samples/` | none | yes |

A **build host** holds an unpacked distribution, `buildomatic/`, `samples/` and `jasperserver-pro.war` at its root, with no `webapps/`, and deploys with buildomatic to application servers elsewhere. jrs-hotfix never runs buildomatic: `js-ant deploy-webapp-pro` stays the operator's, and it deploys the WAR at the distribution's root, the one jrs-hotfix hotfixes in place (checked in `buildomatic/bin/app-server.xml` of 10.0.0). See [A build host](Operations-and-Workflows#a-build-host).

## Hosts

| | Supported |
|---|---|
| Operating system | Windows (x86-64), Linux (x86-64). Another OS or architecture is refused at start with the observed values ([ADR-0002](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/decisions/0002-portable-archive-with-jlink-runtime.md)) |
| Java | None needed: the archive bundles a Java 21 runtime, used only by jrs-hotfix. The plain `jrs-hotfix.jar` on the release page runs on any Java 21. The server's Java is neither used nor changed |
| Account | The owner of the installation: the Tomcat user or `root` on Linux, an elevated prompt on Windows |

## Service kinds

`service.kind` is detected and can be set by hand:

| Kind | Stops and starts with | Notes |
|---|---|---|
| `windows-service` | `sc.exe` on `service.name` | The bundled installer's service. The companion PostgreSQL service is started first when the host lists one |
| `systemd` | `systemctl` on `service.name` | Needs `root` or a unit the account may control |
| `ctlscript` | `service.scriptPath` (`ctlscript.sh stop tomcat`, `start tomcat`) | The bundled installer's script on Linux |
| `catalina` | `service.scriptPath` (`catalina.sh stop` / `start`, `.bat` on Windows) | JRS leaves non-daemon threads, so the JVM may outlive `catalina stop`: set `service.forceStopAfterSeconds` |
| `manual` | You | jrs-hotfix tells you once to stop (later, start) Tomcat and polls the processes until it sees the change or the timeout elapses; the swap still only happens while no Tomcat runs. Needs an interactive session: a run that may not prompt (no terminal, or `--yes`) fails the stop step with a clear message instead of hanging |
| `none` | Nothing | A build host, and a home made for WARs (0.7.0): there is no server, and no plan has a service step. `settings detect` writes it for a distribution; the settings wizard does not offer it as a choice |

`service.stopTimeoutSeconds` (default 180) bounds every stop; `service.forceStopAfterSeconds` ends the JVM when a script outlives it (script kinds only, off by default).

## Between releases of jrs-hotfix

A home written by an earlier release is read as it is: `settings.json`, the runs, the baselines and the merges keep their format, and a newer release adds keys rather than renaming them. The one exception is 0.6, which drops the ledger and converts a 0.5 home once (below). To upgrade, unpack the new archive and use it instead of the old one. The release notes under [`docs/releases/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/releases) say what each release changed and its known limitations.

## What 1.0 changes

1.0.0 was released on 2026-11-17 ([release notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v1.0.0.md)). It fixes two Windows problems found on a real server on 2026-11-16, and what a review of their fixes found around them. A home is read and written as by 0.9.1. A script may need to change in two places:

- **Exit 2, not exit 4, when the home is not a folder.** A home that is a file, a dangling symbolic link or a path below a file is refused before anything is written, with advice for its cause: `--home` or `JRS_HOTFIX_HOME` when you set one, the `./jrs-hotfix` fallback when no settings were found, `jrs-hotfix` beside the WAR with `--war`. For the commands that change a home outside a run (`settings`, `baseline`, `merge`, `runs prune`, `runs abandon`), any other failure to create the run lock is exit 2 as well. 0.9 ended each with `unexpected IllegalStateException`, exit 4, though nothing had changed.
- **`settings detect` can exit 8 or 9 for the home it writes**, when that is not the home the command started in, and **exit 2** (`settings exist already in <home>`) for settings that appeared there while it ran, unless `--yes` was given.

What else an operator notices:

- **`settings detect` works from the distribution's `bin` folder.** With no settings and no `--home`, the home falls back to `./jrs-hotfix`, which in `bin` is the launcher. Detect writes to `<installDir>/jrs-hotfix` and now takes that home's run lock instead of the fallback's, so it neither refuses nor creates `./jrs-hotfix`; run from any other folder it no longer leaves an empty one behind.
- **Shorter run logs on Windows.** Windows cannot open a directory to flush it, and 0.9 logged an `AccessDeniedException` at DEBUG for every attempt, hundreds of lines in one apply. 1.0 does not attempt it on Windows and says so once. Linux, and the flushes of files on both, are unchanged.

## What 0.9 changes

0.9.0 was released on 2026-10-05 ([release notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.9.0.md)). It answers support engineering's test of 0.8.0. A script written for 0.8 needs no change:

- **Nothing is refused that 0.8 accepted.** Two commands are new: `runs abandon <id>` and `baseline import <home>`.
- **A home written by 0.9 stays readable by 0.8.1.** A run closed with `runs abandon` is recorded as a failed run (`FAILED`, exit 4) with one key more, `abandoned`; 0.8.1 lists it as `FAILED`, and `runs prune` keeps its snapshot in both, as for a failed run.
- **The exit-8 message names a third way out**, `runs abandon <id>`, beside `runs resume` and `runs undo`. A script that matched the old wording exactly should match the command names instead.
- **The menu's prompts changed** (the apply options, the conflict rule as a numbered choice, entry 6's "Close job", entry 8's "Its baselines" and the offer to copy the server's). Nothing should drive the menu by script.
- Every file written from an archive's names checks that it stays in its directory (CodeQL alert #1). Valid inputs behave as before.

### 0.9.1

0.9.1 was released on 2026-10-05 ([release notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.9.1.md)). Only the menu changed: entry 8 follows a WAR's waiting merge through. No command, option, message or exit code changed, and a home is read and written as by 0.9.0.

## What 0.8 changes

0.8.0 was released on 2026-10-05 ([release notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.8.0.md)). A script written for 0.7 needs no change:

- **Nothing is refused that 0.7 accepted, and nothing newly accepted** without the new option. No command or option is removed or renamed.
- **`apply --allow-older` is new.** It applies a package older than the build the webapp states, which 0.7 refused outright. Without it such a package is refused with exit 2 as before, with or without `--yes`. At a terminal `apply` now asks first ("Apply this older package anyway? [y/N]", default no). A run applied this way stores `allowOlder` with its arguments, so it resumes with the same plan; a run stored by 0.7 has no such key and is read as without the leave.
- **The menu grew from 7 entries to 11**, keeping 1 to 7 where they were, and asks new questions (see [Guided mode](CLI-Command-Reference#guided-mode)). Nothing should drive the menu by script.
- **Building from source** with a JDK older than 21 now stops at once with a message saying so. The release archives carry their own Java and are not affected.
- A home written by 0.7 is read as it is.

## What 0.7 changes

0.7.0 was released on 2026-10-02 ([release notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.7.0.md)). 0.6.0 was never released on its own, so a 0.5 user meets both: read [Upgrading from 0.5](#upgrading-from-05) as well. A script written for 0.6 needs no change:

- **Nothing is refused.** No command or option is removed or renamed; every 0.6 command line keeps working. `--war` takes a directory too, and `apply --war` takes `--generic` and `--install-out`.
- **Exit 7 is new, from `compare` only**: the inputs differ, or a three-way comparison has conflicts. No other command returns it.
- **Settings of a home made for WARs are rewritten** to `service.kind` `none` (before, a manual service), the first time a `--war` command uses that home; their rollback has no service step. A server's own settings are never rewritten.
- **Baselines written by 0.2 to 0.6 have no installation area.** They are read as they are, and know the webapp only: the installation's files are replaced as in 0.6, and the plan says so and names `baseline add <the vendor's distribution>`, which adds it.
- `scan` prints the installation as a second section, and `verify`'s header counts the installation's files after the webapp's, when the baseline has that area.

## Upgrading from 0.5

0.6.0 was never released on its own; its changes ship with 0.7.0 ([0.6.0 release notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.6.0.md)). This is what changes from 0.5. 0.6 has no ledger: the build the webapp states is the inventory, and only the latest apply can be undone.

### What scripts must change

These are refused from 0.6.0:

| 0.5 | 0.6 | Exit |
|---|---|---|
| `record <package.zip>` | drop it: the build the webapp states is the inventory | 1 |
| `forget <id>` | drop it: there is nothing to forget | 1 |
| `rollback <id>` | `rollback` | 1 |
| `rollback ... --cascade` | `rollback`, once per hotfix to take out, while there is an undo | 1 |
| `scan --package <package.zip>` | `verify <package.zip>` (with a baseline) | 1 |
| `merge status` with no id | `merge list` | 1 |
| `apply` of a package older than the webapp's build | `rollback`, if the newer hotfix is the latest apply | 2 |

`runs rollback <id>` (now `runs undo <id>`) and `--non-interactive` keep working, unlisted. A script that parsed `list` reads two lines now: `on this server: …` and `can be undone:  …`.

### The home is converted once

The first command of 0.6 that changes anything converts a home written by 0.1 to 0.5, under the run lock:

1. The newest hotfix the ledger lists as installed by jrs-hotfix (`INSTALLED`, origin `TOOL`), whose snapshot is there and verifies, becomes `undo/`. Without one, there is nothing to undo.
2. The snapshot of a run that failed with exit 4 moves into its run directory, `runs/<runId>/<step>/`.
3. The other snapshots under `snapshots/` are deleted.
4. `ledger.json` is renamed `ledger.json.0.5`, kept for support and never read again.

The conversion is idempotent, so a crash part-way is finished by the next command. Read-only commands (`list`, `verify`) read the old ledger until then and write nothing.

Before switching, finish an interrupted 0.5 job with 0.5 if it is a rollback, or an apply that had reached its last step: 0.6 refuses those with exit 2 and says so. An apply that 0.5 started and a crash interrupted earlier resumes or is undone with 0.6. A pending run blocks the conversion as it blocks every mutating command (exit 8).

After the conversion, only the hotfix that became `undo/` can be taken out with jrs-hotfix; an older one is a backup's job.
