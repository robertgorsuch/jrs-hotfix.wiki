# jrs-hotfix

**The safe way to install a Jaspersoft hotfix.**

`jrs-hotfix` applies, verifies and rolls back the cumulative hotfix packages Jaspersoft Support publishes for JasperReports Server 10.x on Apache Tomcat. Before it changes anything it shows the plan and asks for confirmation; if a step fails it puts things back. What is installed is read from the server itself, and the latest apply can be undone. On a customized server it keeps what the site changed, in the webapp and in the installation's `buildomatic/` and `samples/`. It can also make a hotfixed WAR from a WAR or a deployed webapp without a server, hotfix a build host that deploys with buildomatic, and compare WARs, webapps and distributions.

- **One download, nothing to install.** Each archive carries its own Java 21 runtime. No JDK, `JAVA_HOME` or PATH change is needed, and the server's Java is neither used nor changed.
- **Works offline.** The only network call is an unauthenticated `GET <baseUrl>/rest_v2/serverInfo` while it waits for the server to come back. No downloads, telemetry or update checks. The documentation page is built in (`jrs-hotfix --docs`).
- **Journaled and reversible.** Each change runs as numbered, idempotent steps. Every step transition is written to the run's journal before it is reported, and a snapshot is taken before any file is touched.
- **The service is stopped for the swap.** Every change under `WEB-INF` happens while Tomcat is down, on Windows and on Linux. No replace-on-restart.
- **A menu or the command line.** Type `jrs-hotfix` on its own for a guided menu that reaches every command and prints the command it runs for each choice; scripts use the commands directly.
- **Supports** JasperReports Server 10.x, Commercial edition, on Apache Tomcat, Windows or Linux x86-64. See [[Compatibility]].

Current release: [v1.0.0](https://github.com/robertgorsuch/jrs-hotfix/releases/latest) ([notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v1.0.0.md)); every release's notes are under [`docs/releases/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/releases).

These pages describe **1.0.0**: `settings detect` run from the distribution's `bin` folder, `settings detect` honoring the run lock of the home it writes, a home that is not a folder refused with exit 2 rather than exit 4, and shorter run logs on Windows. What 1.0 changes: [What 1.0 changes](Compatibility#what-10-changes).

0.9 brought closing an interrupted run as it is (`runs abandon`, the menu's "Close job"), a WAR's home that can use the server's baselines (`baseline import`), and the menu taking you through a waiting merge for a WAR as it does for the server (0.9.1) ([What 0.9 changes](Compatibility#what-09-changes)).

0.8.0 brought a menu that reaches every command and option and takes you through a merge that waits ([Guided mode](CLI-Command-Reference#guided-mode)), and `apply --allow-older` for a package older than the server's build ([What 0.8 changes](Compatibility#what-08-changes)).

0.7.0 brought the installation's `buildomatic/` and `samples/` kept and merged like the webapp, `--war` on a deployed or exploded webapp and `--generic`, `compare`, build hosts, and `apply --war --install-out`. 0.6.0 was never released on its own, so 0.7.0 also brings its changes ([notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.6.0.md)): no ledger, one level of undo, `runs undo`, `merge list`, and `verify` against the site's changes. Moving from 0.5: [Upgrading from 0.5](Compatibility#upgrading-from-05); what 0.7 adds to that: [What 0.7 changes](Compatibility#what-07-changes).

## Quick start

```bash
jrs-hotfix                                        # a menu that shows the command each choice runs
```

Or step by step:

```bash
jrs-hotfix settings detect                        # find the installation, confirm each value, write settings.json
jrs-hotfix verify <package.zip>                   # what the package would do here; changes nothing
jrs-hotfix apply <package.zip>                    # plan, confirm, snapshot, stop, swap, start, keep the undo
jrs-hotfix list                                   # the build this server states, and what rollback would undo
```

On Windows, type `bin\jrs-hotfix.cmd` for `jrs-hotfix`. On Linux, type `bin/jrs-hotfix`. See [[Getting Started]] for the full walkthrough.

## What you can do

| You want to… | Command | Guide |
|---|---|---|
| See what a package would do to this server | `jrs-hotfix verify <package.zip>` | [Getting Started](Getting-Started#4-look-before-you-change-anything) |
| Install a hotfix | `jrs-hotfix apply <package.zip>` | [Operations and Workflows](Operations-and-Workflows#applying-a-hotfix) |
| Take the latest hotfix out again | `jrs-hotfix rollback` | [Operations and Workflows](Operations-and-Workflows#rolling-the-latest-hotfix-back) |
| See the build this server is at, and what `rollback` would undo | `jrs-hotfix list` | [Operations and Workflows](Operations-and-Workflows#what-is-installed) |
| Keep the site's changes on a customized server | `jrs-hotfix baseline add`, `scan`, `verify`, `merge` | [Operations and Workflows](Operations-and-Workflows#customized-servers) |
| Make a hotfixed WAR from a WAR or a deployed webapp | `jrs-hotfix apply <package.zip> --war <in.war \| dir> --out <out.war>` | [Operations and Workflows](Operations-and-Workflows#a-war-as-the-target) |
| Hotfix a build host, which deploys with buildomatic and runs no server | `jrs-hotfix settings detect` in the distribution, then `jrs-hotfix apply <package.zip>` | [Operations and Workflows](Operations-and-Workflows#a-build-host) |
| Compare two WARs, webapps or distributions, or see what two each changed from a third | `jrs-hotfix compare <a> <b>` / `compare <base> <mine> <theirs>` | [Operations and Workflows](Operations-and-Workflows#comparing-wars-webapps-and-distributions) |
| Finish, undo or close an interrupted run | `jrs-hotfix runs resume <id>` / `runs undo <id>` / `runs abandon <id>` | [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting#recovery) |
| See where jrs-hotfix keeps its data | `<installDir>/jrs-hotfix/` | [Getting Started](Getting-Started#where-jrs-hotfix-keeps-its-files) |

## Wiki pages

| Page | Covers |
|---|---|
| [[Getting Started]] | Download, verify, unpack, connect, the first `verify`, where the files are |
| [[CLI Command Reference]] | Every command, the global flags, environment variables and exit codes |
| [[Operations and Workflows]] | How a mutating run works; apply, what is installed, rollback, customized servers and the installation area, the WAR target, build hosts, `compare` |
| [[Architecture and Safety Model]] | Packages, steps and compensation, the journal, the server as the inventory, the undo, the run lock, snapshots and retention |
| [[Security]] | What the tool reads and touches, the one network call, the checksum question, checking a download |
| [[Diagnostics and Troubleshooting]] | Exit codes, recovery, common errors, what to send with a report |
| [[Compatibility]] | Supported versions, editions, application servers, build hosts, service kinds and platforms; what 1.0, 0.9, 0.8 and 0.7 change; upgrading from 0.5 |
| [[Testing Locally]] | The automated test tiers, and trying jrs-hotfix by hand against a test server |

## Source documents

This wiki is a guide. The documents in the repository are the source of truth:

| Document | In the repository | In the tool |
|---|---|---|
| README | [`README.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/README.md) | in every archive |
| Documentation page | [`src/main/resources/docs/README.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/src/main/resources/docs/README.md) | `jrs-hotfix --docs` |
| Design of 0.1 | [`docs/spec.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec.md) | — |
| Design of 0.2 and 0.3 (customized servers, WAR target) | [`docs/spec-customized-servers.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-customized-servers.md) | — |
| Design of 0.6 (no ledger, one level of undo) | [`docs/spec-no-ledger.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-no-ledger.md) | — |
| Design of 0.7 (the installation area, WAR directories, build hosts, `compare`) | [`docs/spec-targets.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-targets.md) | — |
| Decisions | [`docs/decisions/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/decisions) | — |
| Release notes | [`docs/releases/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/releases) | on each release page |
