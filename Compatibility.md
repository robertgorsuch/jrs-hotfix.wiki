# Compatibility

What jrs-hotfix supports, and what it refuses before anything changes.

## JasperReports Server

| | Supported | Notes |
|---|---|---|
| Release | 10.x | The release is read from the `jasperserver-*-<version>.jar` names under `WEB-INF/lib`. A package for another release than the server is refused with exit 2 (`the package is for release X but … is Y`); a WAR or baseline that is not a 10.x webapp is refused with exit 6 |
| Edition | Commercial (`jasperserver-pro`) | The Community edition is out of scope (decided 2026-09-30): its build file `jasperserver.properties` is not read, it is not tested, and a package for one edition is refused on the other with exit 2 |
| Application server | Apache Tomcat | Detection knows Tomcat's layout only: `<installDir>/apache-tomcat` with `webapps/<webappName>`, `conf/server.xml` for the port and `work/Catalina/localhost/<webappName>` for the JSP cache. JBoss EAP, WildFly and containers are not supported |
| Hotfix packages | Official Jaspersoft cumulative packages | The ZIP as Support publishes it: `readme.txt` plus one or both of `jasperserver-pro.zip` and `js-install.zip`, or the same unpacked. Anything else is refused with exit 6. There is no bundle format of jrs-hotfix's own |

The tool was gated live on JasperReports Server 10.0.0 PRO with the cumulative packages of 2026-04-28 and 2026-07-30, on a Windows service and on a Linux script install.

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

`service.stopTimeoutSeconds` (default 180) bounds every stop; `service.forceStopAfterSeconds` ends the JVM when a script outlives it (script kinds only, off by default).

## Between releases of jrs-hotfix

A home written by an earlier release is read as it is: `settings.json`, the runs, the baselines and the merges keep their format, and a newer release adds keys rather than renaming them. The one exception is 0.6, which drops the ledger and converts a 0.5 home once (below). To upgrade, unpack the new archive and use it instead of the old one. The release notes under [`docs/releases/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/releases) say what each release changed and its known limitations.

## Upgrading from 0.5

0.6.0 is on `main` and not yet released; this is what changes when it is ([release notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.6.0.md)). 0.6 has no ledger: the build the webapp states is the inventory, and only the latest apply can be undone.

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
