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
| `manual` | You | jrs-hotfix tells you once to stop (later, start) Tomcat and polls the processes until it sees the change or the timeout elapses; the swap still only happens while no Tomcat runs. Needs an interactive session: a non-interactive run fails the stop step with a clear message instead of hanging |

`service.stopTimeoutSeconds` (default 180) bounds every stop; `service.forceStopAfterSeconds` ends the JVM when a script outlives it (script kinds only, off by default).

## Between releases of jrs-hotfix

A home written by an earlier release is read as it is: `settings.json`, `ledger.json`, the runs, the snapshots and the baselines keep their format, and a newer release adds keys rather than renaming them. To upgrade, unpack the new archive and use it instead of the old one. The release notes under [`docs/releases/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/releases) say what each release changed and its known limitations.
