# jrs-hotfix

**The safe way to install a Jaspersoft hotfix.**

`jrs-hotfix` applies, verifies, records and rolls back the cumulative hotfix packages Jaspersoft Support publishes for JasperReports Server 10.x on Apache Tomcat. Before it changes anything it shows the plan and asks for confirmation; if a step fails it puts things back. On a customized server it keeps what the site changed, and it can make a hotfixed WAR from a WAR without a server.

- **One download, nothing to install.** Each archive carries its own Java 21 runtime. No JDK, `JAVA_HOME` or PATH change is needed, and the server's Java is neither used nor changed.
- **Works offline.** The only network call is an unauthenticated `GET <baseUrl>/rest_v2/serverInfo` while it waits for the server to come back. No downloads, telemetry or update checks. The documentation page is built in (`jrs-hotfix --docs`).
- **Journaled and reversible.** Each change runs as numbered, idempotent steps. Every step transition is written to the run's journal before it is reported, and a snapshot is taken before any file is touched.
- **The service is stopped for the swap.** Every change under `WEB-INF` happens while Tomcat is down, on Windows and on Linux. No replace-on-restart.
- **A command-line tool.** Type `jrs-hotfix` on its own for a guided menu that prints the command it runs for each choice.
- **Supports** JasperReports Server 10.x, Commercial edition, on Apache Tomcat, Windows or Linux x86-64. See [[Compatibility]].

Current release: [v0.3.1](https://github.com/robertgorsuch/jrs-hotfix/releases/latest) ([notes](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.3.1.md)); every release's notes are under [`docs/releases/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/releases).

## Quick start

```bash
jrs-hotfix                                        # a menu that shows the command each choice runs
```

Or step by step:

```bash
jrs-hotfix settings detect                        # find the installation, confirm each value, write settings.json
jrs-hotfix verify <package.zip>                   # what the package would do here; changes nothing
jrs-hotfix apply <package.zip>                    # plan, confirm, snapshot, stop, swap, start, record
jrs-hotfix list                                   # the installed build and the ledger
```

On Windows, type `bin\jrs-hotfix.cmd` for `jrs-hotfix`. On Linux, type `bin/jrs-hotfix`. See [[Getting Started]] for the full walkthrough.

## What you can do

| You want to… | Command | Guide |
|---|---|---|
| See what a package would do to this server | `jrs-hotfix verify <package.zip>` | [Getting Started](Getting-Started#4-look-before-you-change-anything) |
| Install a hotfix | `jrs-hotfix apply <package.zip>` | [Operations and Workflows](Operations-and-Workflows#applying-a-hotfix) |
| Take a hotfix out | `jrs-hotfix rollback <id>` | [Operations and Workflows](Operations-and-Workflows#rolling-a-hotfix-back) |
| Tell the ledger about a hotfix applied by hand, or a redeployed webapp | `jrs-hotfix record <package.zip>`, `jrs-hotfix forget <id>` | [Operations and Workflows](Operations-and-Workflows#hotfixes-applied-by-hand-and-redeployed-webapps) |
| Keep the site's changes on a customized server | `jrs-hotfix baseline add`, `scan`, `merge` | [Operations and Workflows](Operations-and-Workflows#customized-servers) |
| Make a hotfixed WAR from a WAR | `jrs-hotfix apply <package.zip> --war <in> --out <out>` | [Operations and Workflows](Operations-and-Workflows#a-war-as-the-target) |
| Finish or undo an interrupted run | `jrs-hotfix runs resume <id>` / `runs rollback <id>` | [Diagnostics and Troubleshooting](Diagnostics-and-Troubleshooting#recovery) |
| See where jrs-hotfix keeps its data | `<installDir>/jrs-hotfix/` | [Getting Started](Getting-Started#where-jrs-hotfix-keeps-its-files) |

## Wiki pages

| Page | Covers |
|---|---|
| [[Getting Started]] | Download, verify, unpack, connect, the first `verify`, where the files are |
| [[CLI Command Reference]] | Every command, the global flags, environment variables and exit codes |
| [[Operations and Workflows]] | How a mutating run works; apply, rollback, record and forget, customized servers, the WAR target |
| [[Architecture and Safety Model]] | Packages, steps and compensation, the journal, the ledger, the run lock, snapshots and retention |
| [[Security]] | What the tool reads and touches, the one network call, the checksum question, checking a download |
| [[Diagnostics and Troubleshooting]] | Exit codes, recovery, common errors, what to send with a report |
| [[Compatibility]] | Supported versions, editions, application servers, service kinds and platforms |
| [[Testing Locally]] | The automated test tiers, and trying jrs-hotfix by hand against a test server |

## Source documents

This wiki is a guide. The documents in the repository are the source of truth:

| Document | In the repository | In the tool |
|---|---|---|
| README | [`README.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/README.md) | in every archive |
| Documentation page | [`src/main/resources/docs/README.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/src/main/resources/docs/README.md) | `jrs-hotfix --docs` |
| Design of 0.1 | [`docs/spec.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec.md) | — |
| Design of 0.2 and 0.3 (customized servers, WAR target) | [`docs/spec-customized-servers.md`](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/spec-customized-servers.md) | — |
| Decisions | [`docs/decisions/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/decisions) | — |
| Release notes | [`docs/releases/`](https://github.com/robertgorsuch/jrs-hotfix/tree/main/docs/releases) | on each release page |
