# Getting Started

From download to the first `verify` in about ten minutes.

## Before you start

- **Run jrs-hotfix on the JasperReports Server host.** Only the WAR target (`apply --war`, `scan --war`, `merge prepare --war`) works anywhere; see [A WAR as the target](Operations-and-Workflows#a-war-as-the-target).
- **Use the account that owns the installation.** On Linux, the user that installed JasperReports Server and runs its Tomcat, or `root` when a systemd unit controls it. On Windows, an elevated Command Prompt.
- **Have the package as Jaspersoft Support published it**: a `.zip` holding `readme.txt` plus one or both of `jasperserver-pro.zip` (paths under the webapp) and `js-install.zip` (paths under the installation). Do not unpack or repack it. Note the checksum shown on the support portal: `apply` prints the file's SHA-256 and asks whether they match.
- **Platforms:** Windows or Linux on x86-64, JasperReports Server 10.x Commercial edition on Apache Tomcat. Anything else is refused with exit 6 before anything changes; see [[Compatibility]].
- **No passwords.** jrs-hotfix has no server credentials, no database section and no secret store: it never logs in to the server.

## 1. Download and verify

From [Releases](https://github.com/robertgorsuch/jrs-hotfix/releases/latest), download the archive for your OS and `SHA256SUMS`:

| OS | Archive |
|---|---|
| Windows | `jrs-hotfix-<version>-windows-x64.zip` |
| Linux | `jrs-hotfix-<version>-linux-x64.tar.gz` |

```bash
# Linux: SHA256SUMS lists every file of the release
sha256sum -c --ignore-missing SHA256SUMS
```

```bat
:: Windows: compare with the archive's line in SHA256SUMS (or Get-FileHash in PowerShell)
certutil -hashfile jrs-hotfix-<version>-windows-x64.zip SHA256
```

Each release also carries `jrs-hotfix.jar` for a host that already has Java 21. There is no code signing yet: the checksums prove an archive arrived intact, not who built it ([ADR-0002](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/decisions/0002-portable-archive-with-jlink-runtime.md)).

## 2. Unpack

```bat
:: Windows 10+ ships tar; Extract All or Expand-Archive work too
tar -xf jrs-hotfix-<version>-windows-x64.zip -C C:\Jaspersoft
cd C:\Jaspersoft\jrs-hotfix-<version>
```

```bash
# Linux
tar -xzf jrs-hotfix-<version>-linux-x64.tar.gz -C /opt
cd /opt/jrs-hotfix-<version>
```

| Path | Purpose |
|---|---|
| `bin/jrs-hotfix`, `bin\jrs-hotfix.cmd` | Launcher (Linux, Windows). Runs only the bundled runtime and ignores `JAVA_HOME` and `PATH` |
| `lib/jrs-hotfix.jar` | The application and its embedded documentation page |
| `runtime/` | Bundled Java 21 runtime, used only by jrs-hotfix |
| `README.md`, `LICENSE` | This guide's source, and the licence |

jrs-hotfix never writes to the unpack directory: everything it keeps lives under the installation (see [below](#where-jrs-hotfix-keeps-its-files)). To upgrade the tool, unpack the new archive and use it instead of the old one.

> **Typing commands.** This wiki writes `jrs-hotfix <command>`. On Windows type `bin\jrs-hotfix.cmd <command>`, on Linux `bin/jrs-hotfix <command>`. With the plain jar: `java -jar jrs-hotfix.jar <command>`.

## 3. Connect to the server

```bash
jrs-hotfix                       # the menu; the first run detects the installation first
jrs-hotfix settings detect       # the same step without the menu, for scripts
```

Detection looks at the command lines of running Tomcat processes, then the vendor's default paths, then (on Windows) the uninstall registry keys, and lists what it found: the install directory, the Tomcat root, the webapp and how the service is controlled (a Windows service, a systemd unit, `ctlscript`, `catalina` or by hand). Confirm each value, pressing Enter to keep it, or type another; `settings.json` is written to the home. When several installations are found, pick one by number or type a path.

The release is read from the `jasperserver-*-<version>.jar` names under `WEB-INF/lib`, the edition from the webapp name and the pro jars. When the process scan is blind (a JVM whose command line this account cannot read), the tool says so rather than reporting no server.

To change one value later, use the menu's entry 8 or `jrs-hotfix settings set <key> <value>`; `jrs-hotfix settings show` prints them all.

### What `settings.json` holds

| Key | Meaning | Default |
|---|---|---|
| `installDir` | JRS installation root | detected |
| `tomcatDir` | Tomcat root | `<installDir>/apache-tomcat` |
| `webappName` | `jasperserver-pro` or `jasperserver` | detected from `webapps/` |
| `service.kind` | `windows-service`, `systemd`, `ctlscript`, `catalina`, `manual` | detected |
| `service.name` | service name (windows-service, systemd) | detected |
| `service.scriptPath` | script path (ctlscript, catalina) | detected |
| `service.stopTimeoutSeconds` | how long a stop may take | 180 |
| `service.forceStopAfterSeconds` | end the JVM if the script outlives this (scripts only, off when absent) | absent |
| `baseUrl` | used only by the wait-for-server probe | `http://localhost:<port from server.xml>/<webappName>` |
| `merge.onConflict` | a properties key both the site and a hotfix changed: `ask`, `mine`, `theirs`, `fail` | absent: `ask` at a terminal, `fail` otherwise |
| `merge.tool` | the command `merge edit` runs, with `{base}`, `{mine}`, `{theirs}`, `{merged}` | absent |

There is no server URL for REST beyond the probe, no credentials, no proxy.

## 4. Look before you change anything

```bash
jrs-hotfix verify /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip
jrs-hotfix list
```

`verify` reads the package and the server and changes nothing. It says whether the package applies here (release, edition, the build the webapp states against the ledger), which files it would replace, add and delete, which settings files keep this server's values, which older libraries it would delete as superseded, and prints the readme's manual steps in full. If it says the package cannot be applied, the message says why and what to do.

`list` prints the build the webapp states about itself (`WEB-INF/internal/jasperserver-pro.properties`), which is the hotfix level of the files on disk whoever put them there, and the entries of the ledger.

**Run `verify` before every apply.** Then go to [Operations and Workflows](Operations-and-Workflows#applying-a-hotfix).

## Where jrs-hotfix keeps its files

Everything is kept in one directory, the **home**: `<installDir>/jrs-hotfix/`. One home per installation, so the ledger is keyed to the server it describes and the snapshots sit on the same volume as the webapp, which makes a restore a rename. `--home <dir>` or `JRS_HOTFIX_HOME` overrides it, for tests, for an installation on a read-only volume, and for the WAR target (where the default is `jrs-hotfix` beside the WAR).

| Path | Contents |
|---|---|
| `settings.json` | The settings above |
| `ledger.json` | The only registry of hotfixes: one entry per hotfix with its state, origin, run and file list |
| `lock` | Run lock: pid and start time of the running command |
| `runs/<runId>/run.json`, `plan.json`, `journal.jsonl`, `run.log`, `notes.txt` | One run: its record, the fingerprinted plan, one journal line per step transition (appended, fsynced), the log, the readme's manual steps |
| `runs/<runId>/staging/` | The payload extracted before the outage; removed at the end |
| `runs/<runId>/stop-service.stopped` | Marker: this run stopped the service |
| `snapshots/<runId>/snapshot/` | apply: `manifest.json` and the replaced and deleted files at their relative paths |
| `snapshots/<rollbackRunId>/pre-rollback-<id>/` | rollback: the files before the rollback |
| `baselines/<id>/` | The vendor's files: a hash for every file of a release's WAR or of a hotfix, and the content of the mergeable ones |
| `merges/<mergeId>/` | A prepared merge: `merge.json`, `report.txt`, and `files/<path>/base|mine|theirs|merged` for each file that needed a merge |
| `wars/webapps/<name>/` | The unpacked copy of the WAR being worked on (`--war`); may be deleted at any time |

Back the home up along with the server. A run interrupted at an installation outside the default paths is found again through the home jrs-hotfix remembers it used last; if that is gone too, pass `--home <installDir>/jrs-hotfix` to `runs resume` or `runs rollback`.

## Next

- [[Operations and Workflows]]: apply, rollback, customized servers, the WAR target
- [[CLI Command Reference]]: every command and flag
