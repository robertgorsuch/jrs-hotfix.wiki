# Security

jrs-hotfix has a small surface: it holds no credentials, it makes one unauthenticated network call, and everything it writes stays under the installation. This page says what it reads, what it touches, what it prints, and how to check a download.

## No secrets

There is no server password, no database section, no secret store and no proxy setting. `settings.json` holds paths, the service, and the probe URL; see [Getting Started](Getting-Started#what-settingsjson-holds). jrs-hotfix never logs in to JasperReports Server.

The installer-written files it merges (`js.jdbc.properties`, `hibernate.properties`, `keystore.init.properties`, `js.quartz.properties`) do hold passwords. The merge keeps this server's values, and the plan names the **keys** it kept, never the values. The files as they were are in the snapshot, with the permissions and owner they had. buildomatic's `default_master.properties` holds the database password too; it is the site's own file, and a hotfix never replaces it (0.7.0).

## Redaction

Every line that leaves the process, on the terminal or in `runs/<runId>/run.log`, passes a redactor: well-known patterns (`password=`, `Authorization:`, `JSESSIONID=`, `Bearer <token>`, keystore passwords) are masked even when nothing registered the value, and a value registered at runtime is masked in its raw, Base64, URL-encoded and JSON-escaped forms. Redaction is an engine guarantee: events pass the redactor before any sink sees them.

## The network

The one call is `GET <baseUrl>/rest_v2/serverInfo`, unauthenticated, while `wait` polls for the server to come back after a start; `baseUrl` defaults to `http://localhost:<port from server.xml>/<webappName>` and is used for nothing else. There are no downloads, no telemetry and no update checks. jrs-hotfix opens no listening socket.

## What is touched on the server

- Files under `<tomcatDir>/webapps/<webappName>/` and under the installation, as the package's readme says, and only while the service is stopped. Every replaced or deleted file is in the snapshot first.
- `<tomcatDir>/work/Catalina/localhost/<webappName>`, the JSP cache, removed after a swap or a restore as the vendor's readme requires.
- The service, through the controller the settings name: `sc.exe` for a Windows service, `systemctl` for a unit, the `ctlscript` or `catalina` script, or nothing for `manual`. Processes are started with arguments as lists, never through a shell.
- On a build host (0.7.0): the distribution's `jasperserver-pro.war`, replaced in place once the hotfixed one is checked, and its `buildomatic/` and `samples/`; there is no service, and buildomatic is never run. With `apply --war --install-out <dir>`, that installation tree, after a snapshot.
- The home, `<installDir>/jrs-hotfix/`: settings, runs and their snapshots, the undo of the latest apply, baselines, merges. Beyond these, only the output of `apply --war --out` and of `compare --out` is written, and `compare`'s temporary copies of its inputs under the system's temporary directory, removed when it ends; the unpack directory is never written to.

The readme's manual steps (SQL, properties to add) are printed and saved to `runs/<runId>/notes.txt`; **none of them is run**.

## Who runs it

The account that owns the installation: the user that installed JasperReports Server and runs its Tomcat on Linux (`root` when a systemd unit controls the service), an elevated prompt on Windows. Preflight checks, without changing anything, that this account can write the webapp and the install tree and stop the service; file owners are restored with the files on a rollback.

## The package

`apply` prints the SHA-256 of the package and asks **Does this checksum match the support portal? [y/N]**. That answer stands in for a signature: an official package carries none, so the checksum on the portal is what says the file is the one Support published. The answer, or that it was skipped with `--yes`, is journaled and written to the run log. A file that is not an official package (no `readme.txt` beside `jasperserver-pro.zip` or `js-install.zip`), or whose paths would escape the webapp or the installation, is refused with exit 6.

## Checking a download

Each release page carries `SHA256SUMS`, which lists every file of the release:

```bash
sha256sum -c --ignore-missing SHA256SUMS                       # Linux
certutil -hashfile jrs-hotfix-<version>-windows-x64.zip SHA256  # Windows; compare with the archive's line
```

The checksums prove an archive arrived intact, not who built it: there is no code signing yet ([ADR-0002](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/decisions/0002-portable-archive-with-jlink-runtime.md)). The bundled Java runtime is part of the release, so a security update to it needs a new release.

## Reporting

Report a vulnerability privately, never in a public issue: [open a private security advisory](https://github.com/robertgorsuch/jrs-hotfix/security/advisories/new) from the repository's **Security** tab, or email the maintainer as [`SECURITY.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/SECURITY.md) says. That policy lists the supported versions (the latest release only), what to include, and what is in scope; a vulnerability in JasperReports Server or a hotfix package's content is for Jaspersoft Support.

Anything that is not a vulnerability is an [issue](https://github.com/robertgorsuch/jrs-hotfix/issues/new/choose), through the bug report or feature request form; [`CONTRIBUTING.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/CONTRIBUTING.md) says what each asks for and how to propose a change.
