# Operations and Workflows

Task guides for the commands that change a server. Examples use Linux paths; on Windows, use paths like `C:\Downloads\hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip`. Every command here is also reachable from the guided menu (`jrs-hotfix` on its own), which prints the command line before running it.

## How a mutating run works

`apply`, `rollback`, `runs resume` and `runs rollback` all follow the same path:

1. **Pending runs block everything.** If an earlier run never finished (crash, reboot, Ctrl-C), the command exits **8** and prints the `runs resume` and `runs rollback` commands to run first.
2. **The plan comes first.** You see the package, the files replaced, added and deleted, the settings files that keep this server's values, the files merged or kept, the superseded libraries, the warnings (`!`), the first lines of the readme's manual steps, the numbered steps, and `nothing has changed`. `--plan` stops here with exit 0.
3. **Confirmation.** `Run this plan? [y/N]`, unless `--yes`. With no terminal and no `--yes`, the command exits **2**.
4. **Execution under the run lock.** Each step's transition is appended to `runs/<runId>/journal.jsonl` and fsynced before it is shown: `✔ 03 snapshot 0.4s` (`OK` where the output encoding cannot carry the glyph). The other symbols are `✖` failed, `↻` retry, `↩` rolled back and `-` skipped.
5. **On failure.** The failing step's partial work is undone first, then every succeeded step back to the start of its phase is compensated newest first, and the command exits **3**. If a compensation fails, it exits **4** and names the files and the snapshot.
6. **Ctrl-C.** The step in flight is given up to 30 s to finish or is compensated, never abandoned; then every succeeded step is compensated, and the command exits **5**. A run that was killed outright (a crash, a reboot, a power cut) is left pending: finish it with `runs resume` or undo it with `runs rollback`.
7. **The outcome** names the step, the cause, the affected paths, the snapshot and the next action, and the readme's manual steps are printed again. If the journal itself cannot be written, the run stops at once rather than continue unrecorded, and names the two recovery commands.

A plan is fingerprinted (settings, installed release, package, target files); a rebuilt plan whose fingerprint differs is refused.

---

## Applying a hotfix

This is the whole procedure for a package such as `hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip`:

1. Download it and note the checksum shown on the support portal.
2. `jrs-hotfix verify /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip`: what it would do here, and the manual steps in full. Nothing changes.
3. `jrs-hotfix apply /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip`. It prints the file's SHA-256 and asks **Does this checksum match the support portal? [y/N]**. Answer yes only after comparing them: that answer stands in for a signature, and it is journaled.
4. Read the plan and confirm. The service is stopped for the swap and started again.
5. `jrs-hotfix list` shows it as `JRSHF-10.0.0-20260730-0457`; `jrs-hotfix rollback JRSHF-10.0.0-20260730-0457` puts every file back.

Unattended runs pass `--yes` after checking the checksum yourself; the run log says whether it was confirmed or skipped.

### The steps

1. **preflight**: the installed release and edition match the readme; the hotfix is not installed already; the build the webapp states agrees with the ledger (see [below](#hotfixes-applied-by-hand-and-redeployed-webapps)); there is free space for staging and the snapshot; the webapp and install tree are writable; no run is pending; an add whose target already exists on disk becomes a replace.
2. **snapshot**: copy every file the package will replace or delete into `snapshots/<runId>`, with hashes.
3. **stage**: extract the payload into `runs/<runId>/staging`, merge the settings files, and hash every file. With a baseline, the merged files come from the merge workspace.
4. **stop**: stop the service and wait for its JVM to end within `service.stopTimeoutSeconds`; force-stop only when `service.forceStopAfterSeconds` is set.
5. **swap**: move each staged file into place (replace, add) or into the snapshot (delete); skip a file already at the target hash; refuse if any target is still locked.
6. **clear the JSP cache**: remove `<tomcatDir>/work/Catalina/localhost/<webappName>`, as the vendor's readme requires; Tomcat compiles the pages again on first use.
7. **start**: start the service, the companion PostgreSQL service first when the host has one.
8. **wait**: poll `<baseUrl>/rest_v2/serverInfo` until the server answers, capped.
9. **record**: write the ledger entry `INSTALLED` with the file list, and the package's files as the hotfix's baseline; remove the staging directory.

### How the package is read

- The webapp archive (`jasperserver-pro.zip`) lands under `webapps/<webappName>/`, the installer archive (`js-install.zip`) under the installation, which is where the vendor readme says to extract them.
- A file already on the server is replaced, one that is not is added, and the readme's deleted list plus its "Important" globs are deleted. jrs-hotfix never deletes a file the package itself installs, and never a file the site added that only a pattern matches.
- Everything is snapshotted, so a rollback puts the previous files back one by one, instead of the readme's "copy your backup of the webapp over the top".
- The readme's manual steps (SQL for particular databases, properties to add, settings to apply again in files the package overwrites) are carried as they are, every line: `verify` prints them, the plan shows the first lines of each section, and the run prints them again at the end and saves them to `runs/<runId>/notes.txt`. **jrs-hotfix runs none of them.**

### Settings files keep this server's values

The installer writes values for one server into four properties files of the webapp: `WEB-INF/js.quartz.properties`, `WEB-INF/js.jdbc.properties`, `WEB-INF/classes/hibernate.properties` and `WEB-INF/classes/keystore.init.properties`. When a package ships one of them and the server's file holds other values, jrs-hotfix installs the package's file with the server's values: a key both have keeps the server's value, a key only the package has is taken from the package, and a key only the server has is carried over under a comment at the end. The plan names the keys, never the values. Where a fix depends on the package's value of a kept key, set it by hand. The server's comments are not carried; the file as it was is in the snapshot.

`META-INF/context.xml` and the `META-INF/*-jdbc.xml` files hold the database connection the installer wrote. When a package ships one and the server has it, the server's file stays: it is not snapshotted, staged or swapped, and the ledger does not list it. If the package's copy differs, the plan and `notes.txt` show it, so that what the hotfix changed can be carried over by hand.

Every other `.xml` and `.properties` file the package ships is replaced, and the plan names the ones in the webapp: settings you changed in them must be applied again. That is so on a server without a baseline; with one, see [Customized servers](#customized-servers).

### Superseded libraries

A library under `WEB-INF/lib` that is an older version of one the package brings, and that the readme's lists do not name, is deleted as superseded when the ledger or a baseline knows it as the vendor's: a library an earlier hotfix brought (applied by jrs-hotfix, or recorded), or the release's. The plan lists them under their own heading, they go into the snapshot, and a rollback puts them back; `--keep-superseded` leaves them, and the choice is stored with the run so a rebuilt plan keeps it.

A library nothing knows may be the site's own: it is reported and left, with one exception. When such a library is a **web fragment** (it holds `META-INF/web-fragment.xml`, as `log4j-jakarta-web` does), leaving it beside the newer one makes Tomcat refuse to deploy the whole webapp (`More than one fragment with the name [log4j] was found`), so `apply` and `verify` refuse with exit 2 and say what to do: `record` or `baseline add` the hotfix that brought it, and it is deleted as superseded; or remove it by hand if it is the site's.

This came from a field test of 0.3.0: the package of 2026-07-30 brings log4j 2.25.4 and its readme deletes the release's 2.24.3, but the 2.25.3 that the hotfix before it brought is named in no list, so it stayed beside 2.25.4 and the server would not start ([v0.3.1](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.3.1.md)).

---

## Rolling a hotfix back

```bash
jrs-hotfix list
jrs-hotfix rollback JRSHF-10.0.0-20260730-0457 --plan
jrs-hotfix rollback JRSHF-10.0.0-20260730-0457
jrs-hotfix rollback JRSHF-10.0.0-20260428-1437 --cascade     # when a later hotfix owns some of its files
```

`rollback` restores the hotfix's snapshot: replaced files come back exactly as they were, files the hotfix added are removed, and files it deleted are restored. The files as they are before the rollback go into `snapshots/<rollbackRunId>/pre-rollback-<id>/` first.

- **Last in, first out.** If a newer installed hotfix owns any of the same files, the rollback is refused and names the blocking ids. `--cascade` rolls the blocking hotfixes back newest first, then the one asked for. Each hotfix of a cascade is its own stop, restore, start and wait: N hotfixes cost N outages ([ADR-0001](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/decisions/0001-one-outage-per-cascaded-hotfix.md)), and the first stop checks that every snapshot of the chain is present and intact before the service goes down.
- The restore is per file and idempotent, so a crash mid-restore resumes cleanly. The JSP cache is cleared after it, as after a swap.
- An entry with state `RECORDED` (a hotfix applied by hand) has no snapshot and cannot be rolled back by this tool.
- A merged file (customized servers) is restored byte for byte from the snapshot, like every other file.

---

## Hotfixes applied by hand, and redeployed webapps

`jrs-hotfix list` and the menu's first line show the build the webapp states about itself (`WEB-INF/internal/jasperserver-pro.properties`), which is the hotfix level of the files on disk whoever put them there. `apply` and `verify` compare it with the ledger:

| The webapp states | The ledger | Result |
|---|---|---|
| the newest installed or recorded entry's build | | ok |
| the package's build | no entry for it | refused, exit 2: the hotfix is on the server but not in the ledger; `jrs-hotfix record <package.zip>` tells the ledger (even when a file or two differ) |
| a newer build than every entry | | a warning that a hotfix was applied outside jrs-hotfix, and the run goes on; refused when a merge is requested, because the base cannot be established without that package |
| an older build than the newest `INSTALLED` entry | | refused, exit 2: the webapp was replaced under the ledger (redeployed from a WAR?). If the webapp is right, `jrs-hotfix forget <id>` for that entry and every later one; if the ledger is right, put back the webapp |
| no build | | a warning, and the run goes on |

A hotfix whose files are all in place already, with nothing left to delete, is refused the same way: the outage would change nothing.

```bash
jrs-hotfix record /tmp/hotfix_JRSPro10.0.0_cumulative_20260428_1437.zip   # applied by hand: enter it as RECORDED
jrs-hotfix forget JRSHF-10.0.0-20260730-0457                              # redeployed from a WAR: take the stale entry out
```

`record` touches nothing on the server and its entry cannot be rolled back; it does make the hotfix's libraries known, so the next package deletes the ones it supersedes. `forget` leaves the snapshot until `runs prune`.

---

## Customized servers

jrs-hotfix can tell what a site changed in the webapp, given the vendor's own files to compare with. They are kept in the home as baselines:

```bash
jrs-hotfix baseline add /opt/jasperreports-server-pro-10.0.0/jasperserver-pro.war   # the release as the vendor shipped it
jrs-hotfix baseline add /tmp/hotfix_JRSPro10.0.0_cumulative_20260428_1437.zip      # a hotfix that is already on the server
jrs-hotfix baseline list
jrs-hotfix baseline remove <id>
```

The WAR is the one the server was installed from (the directory that holds it, or an unpacked copy, will do). It is read as a stream; the baseline keeps a hash of every file and the content of the files that can be merged: settings, XML and pages. When a hotfix is on the server, its package is needed too, because the files it replaced are the vendor's and not the site's. A baseline must fit the build the webapp states: the release's WAR overlaid with the hotfix baselines up to that build. Every `apply` writes the package's files as the hotfix's baseline, so after the first one you supply nothing.

### Scan

```bash
jrs-hotfix scan
jrs-hotfix scan --package /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip
```

`scan` compares every file of the webapp with the baseline and changes nothing. Its first line is the answer, `vanilla: no vendor file was changed` or `customized: N changed, M added, K removed`, and the files follow, each with its class:

| Class | Paths | How a collision is merged |
|---|---|---|
| **P** properties | `*.properties` | by key; keys both changed follow the conflict rule |
| **T** pages | `*.jsp`, `*.jspf`, `*.tag`, `*.tld`, `*.html` outside `scripts/` and `optimized-scripts/` | by line; you resolve what is not clean |
| **X** reviewed XML | `WEB-INF/applicationContext*.xml`, `WEB-INF/web.xml`, `WEB-INF/*-servlet.xml`, `META-INF/context.xml`, other `*.xml` under `WEB-INF` | by line, then checked; you always confirm |
| **G** generated | `scripts/**`, `optimized-scripts/**`, `*.js`, `*.js.map`, `*.css` | never: the package's copy lands, the plan lists the file, the snapshot keeps the site's copy; `merge resolve … --mine` keeps the site's copy instead (0.5.0) |
| **B** binary | `*.jar`, `*.class`, images, fonts, everything else | never: as G |

Files that differ in line ends only are equal. Files the installer fills in for one server are listed as `INSTALLER` and are not customizations; logs and built scripts are counted, not listed; a deployed `WEB-INF/applicationContext-externalAuth*.xml` is listed under its own heading, "External authentication", because it is the site's own file made from a sample and no package replaces it. Exit 0 either way, 2 when there is no baseline that fits this installation.

With `--package`, the scan adds what the package would meet: for each file it ships, whether only the vendor changed it (replaced), only the site (kept), or both (a collision). When the package changes a file under `samples/externalAuth-sample-config`, a warning names each deployed external-authentication file and each sample the package changed: those changes are ported by hand.

### Apply with a merge

With a baseline that fits, `apply` no longer replaces what the site changed. It first prepares a merge (or you prepare one ahead of the outage), which decides every file the package ships under the webapp:

| The file | What happens |
|---|---|
| only the vendor changed it, or it is new | the package's copy lands |
| only the site changed it | it is kept: not written, not snapshotted, listed in the ledger as kept |
| both changed a properties file | merged by key: the vendor's value where only the vendor changed a key, the site's where only the site did |
| both changed a page | merged by line |
| both changed an XML file under `WEB-INF` | merged by line, then checked, and always confirmed by you |
| both changed a script, a stylesheet or a binary file | the package's copy lands and the plan lists the file, so that you carry the change over by hand; or `merge resolve <mergeId> <path> --mine` keeps the site's copy, and the hotfix's change in that file is skipped (0.5.0) |
| the installer wrote it | properties keep this server's values; `context.xml` and the `*-jdbc.xml` files stay |
| the site added it and a pattern of the readme would delete it | it stays: only a file a baseline or an earlier hotfix knows is the vendor's leftover |

A key, or a line, that both sides changed differently is a **conflict**. For a properties key the rule is `--on-conflict` (or the setting `merge.onConflict`): `ask` leaves the file for you, `mine` and `theirs` take one side and write the other beside it as a comment, `fail` is `ask` with exit 2. The default is `ask` at a terminal and `fail` otherwise: neither side wins silently. Two changes on neighbouring lines of a page or an XML file count as a conflict too.

```bash
jrs-hotfix merge prepare /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip   # ahead of the outage
jrs-hotfix merge status <mergeId>                              # every file and its state; exit 0 when none waits
jrs-hotfix merge show <mergeId> <path>                         # what the site changed, what the hotfix changed
jrs-hotfix merge resolve <mergeId> <path> --merged [<file>]    # install the merged text
jrs-hotfix merge resolve <mergeId> <path> --mine | --theirs    # keep the server's file, or take the hotfix's (a script, stylesheet or binary file too)
jrs-hotfix apply /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip --merge <mergeId>
```

While a file waits for you, `apply` refuses with exit 2 and nothing on the server is touched. The workspace is `merges/<mergeId>/` in the home; `--merged` takes its `files/<path>/merged`, which you edit with your own editor, or the file you name. It is refused while it holds a conflict marker, and an XML file must be well-formed, define no bean, filter, servlet or listener twice (beyond the count the vendor's own file has), and neither bring back a bean the site removed nor lose one the site added. The three sides are plain files under `files/<path>/` (`base`, `mine`, `theirs`), so any merge tool can be pointed at them.

The merged files are staged, swapped, snapshotted and rolled back like every other file. The plan is built from the package and the merge alone: a file edited on the server after the merge was prepared stops the apply (exit 2, `changed since the merge was prepared`), and a run that was interrupted resumes with the same merged files. `verify` on an installed hotfix says which files were merged and which were kept.

`jrs-hotfix runs prune` removes hotfix baselines older than the newest two and merges no installed hotfix was applied with.

**Without a baseline** nothing of this applies: the package is applied as [above](#applying-a-hotfix), every file it ships is replaced, and only the installer-written files are spared. **With baselines that do not fit** the build the webapp states (a hotfix applied by hand whose package was never added), `apply` is refused with exit 2 rather than run blind; add that package with `baseline add`, or remove the baselines.

---

## A WAR as the target

```bash
jrs-hotfix apply /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip \
    --war /build/jasperserver-pro.war --out /build/jasperserver-pro-hotfixed.war
```

This makes a hotfixed WAR from a WAR and touches no server: no service, no snapshot, no rollback. The input is never modified, and the output is the one file written: what it carries is stated by its own `WEB-INF/internal/jasperserver-pro.properties`, as on a server, and the run's record is under `runs/<runId>/` in the home. (0.3.x also wrote a `<out.war>.jrs-hotfix.json` beside the output; nothing read it, and it can be deleted.) The same merge applies: `scan --war <in.war>` and `merge prepare <package.zip> --war <in.war>` read the site's files from the WAR, and a merge prepared for a WAR is what `apply --war` uses, by itself or with `--merge <mergeId>`.

- The home is `--home` (or `JRS_HOTFIX_HOME`), else `jrs-hotfix` beside the WAR. The baseline of the release goes into that home as for a server; the hotfix's baseline is written by every `apply --war`, so the next hotfix on the output WAR is compared with it.
- The WAR is unpacked under `<home>/wars/` while it is worked on, one WAR at a time; that copy may be deleted at any time.
- Files of `js-install.zip` (`buildomatic`, `samples`) are not part of a WAR: the plan says how many were left out, and they are applied on the server the WAR is deployed to.
- A WAR is not a server's inventory: `apply --war` writes no ledger entry. The server that deploys the output knows the hotfix through `jrs-hotfix record <package.zip>` there.

---

See also: [[Diagnostics and Troubleshooting]] for what to do after a non-zero exit.
