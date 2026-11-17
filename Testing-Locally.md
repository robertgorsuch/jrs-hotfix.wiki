# Testing Locally

How to test jrs-hotfix on your own machine. Part A is the automated test suite, for contributors changing the code. Part B is trying the tool by hand against a JasperReports Server, for contributors and testers alike.

## Before you start

- **For Part A:** a clone of the repository, JDK 21 and Maven 3.9+ (the Maven Wrapper in the repository is enough). Your default `java` may be older: `scripts/mvn.sh` looks for JDK 21 in the usual places and selects it; set `JRSHOTFIX_JDK` to the JDK 21 home when it is elsewhere. From 0.8.0 a build run with an older JDK stops at once with `jrs-hotfix builds with JDK 21 or later; set JAVA_HOME to one` (a `maven-enforcer-plugin` rule), where before it failed later in the formatter or with `release version 21 not supported`.
- **For Part B:** the release archive (no JDK needed), or a jar you built and tested in Part A, and a JasperReports Server 10.x you may change, plus a real cumulative package from Support. **Use a test server, never production.**
- **Scripts:** on Windows use `scripts\fast.cmd` and `scripts\mvn.cmd` from `cmd`, or `scripts/fast.sh` and `scripts/mvn.sh` from Git Bash. On Linux use the `.sh` scripts.

---

## A. The automated tests

There are three tiers. Work in the first two; the third is the full gate.

| Tier | Command | Use it |
|---|---|---|
| 1. Named tests | `scripts/fast.sh test <TestClass[,TestClass]>` | After every edit |
| 2. Acceptance | `scripts/fast.sh accept [TestClass]` | Before a pull request that touches a command or a step |
| 3. Full `verify` | `scripts/mvn.sh verify` | Before a pull request, and in CI |

### Tier 1: the tests you touched

```bash
scripts/fast.sh test ApplyPlanTest
scripts/fast.sh test MergeCommandsTest,WarCommandsTest
scripts/fast.sh fmt                    # google-java-format, before committing
```

The command compiles with Error Prone and `-Werror`, then runs only the named unit-test classes, with the coverage floor and the format check off. Do not run `mvn -Dtest=...` directly: it needs `-Dsurefire.failIfNoSpecifiedTests=false` and `-Djacoco.skip=true` (a partial run cannot meet the coverage floor), and `fast` sets them for you.

The unit tests run every plan and step against an in-memory platform: fake file ops, a scripted service controller, a scripted process scan. `HotfixFixture` builds a fake installation and a home; `Packages` builds official-looking packages (both inner zips, a readme with deletions and an "Important" glob, manual SQL notes); `SiteFixture` and `Wars` build customized webapps and WARs for the baseline, scan, merge and WAR tests.

The classes 0.7.0 added, all in tier 1:

| Class | Covers |
|---|---|
| `AreaTest` (`baseline`) | The installation's site files and generated files, as measured on 10.0.0 |
| `InstallationAreaTest` (`hotfix`) | A distribution baseline records the installation; `scan` lists what the site changed under buildomatic; a merge keeps, merges and replaces buildomatic's files as the webapp's, and the rollback undoes it; the installer-written files keep this site's values; a baseline that knows the webapp only says buildomatic is replaced |
| `BuildHostTest` (`app`) | A build host hotfixed in place and undone; the site's changes in buildomatic and in the WAR kept and merged; the WAR put back when the apply fails after replacing it; the rollback refused when the WAR changed since the apply; `apply --war --install-out` patching an installation tree and undoing it |
| `CompareTest` (`compare`) | Two webapps; a WAR and its unpacked copy the same; three inputs decided as a merge decides and the result written; properties both changed on other keys merged; a distribution's two areas, compared only where shared; a package read as its two areas; absent or foreign inputs refused; `--show` as a unified diff |
| `CompareCommandTest` (`app`) | The report and the exit codes, `--out` and a wrong `--out` refused, `--show`, the server against the vendor's WAR |

`WarCommandsTest` gained a deployed webapp turned into a WAR without writing the directory, `--generic`, and `--generic` refused without `--war`; `BaselineStoreTest` a distribution ZIP with the WAR inside and a baseline written before 0.7 read as one without an installation area; `WarFileTest` a webapp directory copied and assembled into a WAR. 0.7.0 added no acceptance class: the build host and `--install-out` are covered through the commands by `BuildHostTest`, which runs them in-process against a fixture distribution in a temporary directory.

```bash
scripts/fast.sh test AreaTest,InstallationAreaTest,BuildHostTest,CompareTest,CompareCommandTest
```

0.8.0 added no class; its tests went into existing ones, all in tier 1:

| Class | Gained |
|---|---|
| `MenuTest` (`app`) | Each of entries 8 to 11; `runs show` and `runs prune`; every changing entry refused while a run is pending; the merge follow-through deciding each file, a refused decision asked again, Enter stopping, and nothing more without a waiting merge; the apply options carried into the apply run again; a WAR's merges in its own home |
| `MergeCommandsTest` (`app`) | The waiting merge found for exactly the package applied, by its SHA-256, and gone once resolved |
| `CommandsTest` (`app`) | An older package refused with `--yes`, applied and rolled back with `--allow-older`; at a terminal, declined then accepted; the package's own build never asked about |
| `PreflightTest`, `ApplyPlanTest` (`hotfix`) | The allowed older package a warning, not a refusal; the package's own build refused even when allowed; `allowOlder` stored with the run's arguments |

```bash
scripts/fast.sh test MenuTest,MergeCommandsTest,CommandsTest,PreflightTest,ApplyPlanTest
```

0.9.0 added no class either:

| Class | Gained |
|---|---|
| `CommandsTest` (`app`) | `runs abandon` after a run stopped the service: what it shows, nothing touched, recorded as `FAILED`/4 and `abandoned`, `ABANDONED` in `runs list`, kept by `prune`, a second close refused, the next apply running; refused without `--yes` off a terminal and for an unknown run |
| `WarCommandsTest` (`app`) | A deployed webapp's home with no baseline refused and naming `baseline import`; scanned with the server's baseline once imported |
| `BaselineStoreTest` (`baseline`) | `importFrom` copying once and leaving both homes readable; names that would escape a baseline refused |
| `MenuTest` (`app`) | "Close job"; a WAR hotfixed while the server has an interrupted run; the offer to copy the server's baselines, accepted and declined, and "Its baselines"; the reworded apply options |
| `CompareTest` (`compare`) | A webapp and a distribution whose names climb out refused, with nothing written outside |

```bash
scripts/fast.sh test CommandsTest,WarCommandsTest,BaselineStoreTest,MenuTest,CompareTest
```

0.9.1 added no class:

| Class | Gained |
|---|---|
| `MenuTest` (`app`) | A WAR's waiting merge decided in the WAR's own home and the WAR hotfixed again with `--generic --merge <id> --keep-superseded`; stopping part way, with where it continues |
| `WarCommandsTest` (`app`) | On a real `apply --war` that waits, `RootCommand.waitingIn` finding exactly that merge in the WAR's home, and nothing once it is resolved |

```bash
scripts/fast.sh test MenuTest,WarCommandsTest
```

1.0.0 added no class:

| Class | Gained |
|---|---|
| `CommandsTest` (`app`) | `settings detect` with no settings and no `--home` from a folder where `jrs-hotfix` is the launcher, and from one where it does not exist (nothing created); the lock of the home detect writes, both with no settings and with settings found in another home (exit 9); settings written into that home while detect runs (exit 2, kept); the advice for a defaulted home and for the home beside a `--war` input; a dangling link and a path below a file as `--home` (exit 2); the exit 2, 8 and 9 gates for all nine commands that change a home outside a run |
| `DurabilityTest` (`platform`) | On Windows, directories not opened and the skip logged exactly once; elsewhere, the directory really opened and forced |

`Fixture.runIn(cwd, …)` in `CommandsTest` resolves the `./jrs-hotfix` fallback in a folder of the test's choosing (`Bootstrap.opener(…, cwd)`), so the fallback is tested without changing the JVM's working directory.

```bash
scripts/fast.sh test CommandsTest,DurabilityTest
```

### Tier 2: the acceptance tests

```bash
scripts/fast.sh accept                 # build the shaded jar, run every acceptance class against it
scripts/fast.sh accept ScenarioTest    # one class
```

The acceptance tests (`src/test/java/…/acceptance/`) run the shaded jar `target/jrs-hotfix.jar` as a process against a fixture: a fake installation with a stand-in Tomcat (a script that starts and stops a sleeping process), a stub server for the wait probe, a home of its own, and the standard packages. They never import the application's classes. What they cover:

| Class | Scenarios |
|---|---|
| `ScenarioTest` | s1 apply on a clean install; s2 a second package over the first; s3 rollback of the latest hotfix restores every file; s4 apply two hotfixes, undo only the later, then nothing is left to undo; s6 after a redeploy the rollback is refused, naming the files, and the package applies again; s7 `--plan` and `verify` touch nothing; s8 exit 9 under a held lock; s9 the manual notes when planning and after the run |
| `CrashRecoveryTest` | Killed after the stop: resume the swap and start the service, or undo the run by starting the service only; killed after the swap: resume the keep-the-undo step (`promote-undo`). The kill point is `JRS_HOTFIX_TEST_PAUSE_AT` |
| `CustomizedServerTest` | s10–s13 what the site changed, kept when the hotfix does not touch it; s11 a hand-applied hotfix's baseline asked for when files are compared; s14 a properties file merged by key; s15–s16 `web.xml` waits for the operator, then applies and rolls back exactly; s17 the installer's values with and without a baseline; s18 a library the site added is never deleted; a file edited between the merge and the apply is refused; a run killed after staging resumes with the merged files |
| `WarTargetTest` | s19 a hotfixed WAR from a customized WAR without touching a server |

Acceptance classes run in two forks at once and share nothing: a new one must use its own `@TempDir`, a dynamic port and a process marker that includes its own directory.

### Tier 3: the full gate

```bash
scripts/mvn.sh verify            # scripts\mvn.cmd verify on Windows
scripts/mvn.sh clean verify      # after any pom change
```

`verify` checks the formatting (`spotless:check`, the first step, so a slip fails in seconds), compiles with Error Prone and `-Werror`, runs every unit test, builds the shaded jar, runs the acceptance tests against it, and enforces the coverage floor (`jacoco.line.minimum` in the pom, report in `target/site/jacoco/index.html`).

CI runs the same gate on Ubuntu and Windows for every push and pull request:

```bash
gh pr checks <n> --watch
gh run watch <run-id> --exit-status
gh run view <run-id> --log-failed
```

Read **both** legs, and check the exit status rather than the last lines of a watch. A Windows machine cannot reproduce Linux file-permission and lock behaviour, and the reverse is also true.

### When a test fails only on your machine

- **A stand-in Tomcat that exits at once.** The fixture's script must run under `/bin/sh` on a machine whose `sh` is `dash` as well as under bash; a test that passes on one and not the other has a script problem, not a product one.
- **Two acceptance tests building the same package.** Building a package twice gives two hashes, and a merge prepared for the first is "for another package" to the second. Build fixtures once per class.
- **After a dependency bump.** An incremental build reuses compiled classes; `clean verify` shows what CI's fresh checkout sees.
- Anything else that fails locally and passes in CI is a bug: open an issue with the test name, the OS and the report from `target/surefire-reports/` or `target/failsafe-reports/`.

### Releasing

A release is a tag: `v<version>` on `main`, with `docs/releases/v<version>.md` written first (the release workflow fails without it). The release workflow builds the shaded jar and the two archives (`scripts/package.sh <version> <linux-x64|windows-x64>`: shaded jar, jlink runtime, launchers), smoke-tests each archive, writes `SHA256SUMS` and publishes the release with the notes. Then bump the pom to the next `-SNAPSHOT`.

---

## B. Trying the tool by hand

### 1. Get a runnable jrs-hotfix

- **The release archive** (recommended): unpack it as in [[Getting Started]] and use `bin\jrs-hotfix.cmd` or `bin/jrs-hotfix`. This tests what ships, including the launchers and the bundled runtime.
- **Your own build:** after a green tier 2 or 3, `target/jrs-hotfix.jar` is the shaded jar. Copy it elsewhere first, because the next build replaces it while you are using it, and run it with JDK 21:

```bash
cp target/jrs-hotfix.jar ~/jrs-hotfix-test.jar
alias jrs-hotfix="$JRSHOTFIX_JDK/bin/java -jar $HOME/jrs-hotfix-test.jar"
```

Do not build with `-DskipTests` to get a jar to try.

### 2. Use a scratch home

Keep test runs away from the server's real home:

```bash
export JRS_HOTFIX_HOME=~/jrs-hotfix-scratch      # or --home <dir> on each command
```

What is installed is read from the server, so a scratch home sees the same build as the real one: `apply` refuses a package whose build the webapp already states or has passed. The undo lives in the home, so a scratch home starts with nothing to undo, and a `rollback` there cannot take out what the real home applied.

### 3. Checks that need no server

```bash
jrs-hotfix --version
jrs-hotfix --docs
jrs-hotfix apply --help
jrs-hotfix apply <package.zip> --war <in.war> --out /tmp/out.war --plan    # the WAR target, with a pristine WAR
jrs-hotfix compare <in.war> <a webapp directory or another WAR>; echo "exit=$?"   # 0 the same, 7 different
```

A build host needs no server either: unpack the vendor's distribution into a scratch directory, run `jrs-hotfix settings detect` there, then `baseline add` the distribution's ZIP and `apply <package.zip> --plan`. Deploying the result with buildomatic is a separate step, never run by jrs-hotfix.

### 4. Read-only checks against a test server

```bash
jrs-hotfix settings detect
jrs-hotfix settings show
jrs-hotfix list
jrs-hotfix verify <package.zip>
jrs-hotfix baseline add <the release's distribution ZIP>             # or its jasperserver-pro.war alone: the webapp only
jrs-hotfix scan                                          # the webapp, then the installation (buildomatic, samples)
jrs-hotfix verify <package.zip>                          # now also against the site's changes
```

### 5. Mutating commands: plan first

```bash
jrs-hotfix apply <package.zip> --plan
jrs-hotfix apply <package.zip>
jrs-hotfix list
jrs-hotfix rollback --plan
jrs-hotfix rollback
jrs-hotfix apply <package.zip>            # apply again after the rollback: the same files, the same result
```

To see the rollback refused, edit a file the hotfix replaced after the apply and run `rollback`: it exits 2 and names the file, before the service is stopped.

Before running one for real on a test server:

- keep a copy of the webapp (or the pristine WAR) as your own safety net, beside the tool's snapshots;
- edit a page, a properties file and `web.xml` by hand first if you want to see the merge: `scan` should list them, the plan should keep or merge them, and a rollback should bring them back byte for byte;
- try a crash: kill the process after the stop and run `runs list`, `runs show <id>`, then `runs resume <id>` or `runs undo <id>`;
- after a failure, read the outcome and `runs show <id>`, and attach `runs/<runId>/run.log` and `plan.json` when you report it.

The live check scripts the maintainer runs before a release (an apply, rollback and re-apply on a Windows service and on a Linux script install, with a real package) are the model for a thorough pass.

### 6. Exit codes

```bash
jrs-hotfix verify <package.zip>; echo "exit=$?"
```

Every command's exit codes are in [[CLI Command Reference]].
