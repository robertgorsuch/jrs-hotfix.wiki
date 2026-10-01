# Operations and Workflows

Task guides for the commands that change a server. Examples use Linux paths; on Windows, use paths like `C:\Downloads\hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip`. Every command here is also reachable from the guided menu (`jrs-hotfix` on its own), which prints the command line before running it.

## How a mutating run works

`apply`, `rollback`, `runs resume` and `runs undo` all follow the same path:

1. **Pending runs block everything.** If an earlier run never finished (crash, reboot, Ctrl-C), the command exits **8** and prints the `runs resume` and `runs undo` commands to run first.
2. **The plan comes first.** You see the package, the files replaced, added and deleted, the settings files that keep this server's values, the files merged or kept, the superseded libraries, the warnings (`!`), the first lines of the readme's manual steps, the numbered steps, and `nothing has changed`. `--plan` stops here with exit 0.
3. **Confirmation.** `Run this plan? [y/N]`, unless `--yes`. Without a terminal nothing prompts: with no `--yes`, the command exits **2**.
4. **Execution under the run lock.** Each step's transition is appended to `runs/<runId>/journal.jsonl` and fsynced before it is shown: `✔ 03 snapshot 0.4s` (`OK` where the output encoding cannot carry the glyph). The other symbols are `✖` failed, `↻` retry, `↩` rolled back and `-` skipped.
5. **On failure.** The failing step's partial work is undone first, then every succeeded step back to the start of its phase is compensated newest first, and the command exits **3**. If a compensation fails, it exits **4** and names the files and the snapshot.
6. **Ctrl-C.** The step in flight is given up to 30 s to finish or is compensated, never abandoned; then every succeeded step is compensated, and the command exits **5**. A run that was killed outright (a crash, a reboot, a power cut) is left pending: finish it with `runs resume` or undo it with `runs undo`.
7. **The outcome** names the step, the cause, the affected paths, the snapshot and the next action, and the readme's manual steps are printed again. If the journal itself cannot be written, the run stops at once rather than continue unrecorded, and names the two recovery commands.

A plan is fingerprinted (settings, installed release, package, target files); a rebuilt plan whose fingerprint differs is refused.

---

## Applying a hotfix

This is the whole procedure for a package such as `hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip`:

1. Download it and note the checksum shown on the support portal.
2. `jrs-hotfix verify /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip`: what it would do here, and the manual steps in full. Nothing changes.
3. `jrs-hotfix apply /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip`. It prints the file's SHA-256 and asks **Does this checksum match the support portal? [y/N]**. Answer yes only after comparing them: that answer stands in for a signature, and it is journaled.
4. Read the plan and confirm. The service is stopped for the swap and started again.
5. `jrs-hotfix list` shows the server at build `20260730_0457`, with `JRSHF-10.0.0-20260730-0457` as what can be undone; `jrs-hotfix rollback` puts every file back.

Unattended runs pass `--yes` after checking the checksum yourself; the run log says whether it was confirmed or skipped.

### The steps

1. **preflight**: the installed release and edition match the readme; the build the webapp states is older than the package's (see [What is installed](#what-is-installed)); there is free space for staging and the snapshot; the webapp and install tree are writable; no run is pending; an add whose target already exists on disk becomes a replace.
2. **snapshot**: copy every file the package will replace or delete into `runs/<runId>/snapshot`, with hashes.
3. **stage**: extract the payload into `runs/<runId>/staging`, merge the settings files, and hash every file. With a baseline, the merged files come from the merge workspace.
4. **stop**: stop the service and wait for its JVM to end within `service.stopTimeoutSeconds`; force-stop only when `service.forceStopAfterSeconds` is set.
5. **swap**: move each staged file into place (replace, add) or into the snapshot (delete); skip a file already at the target hash; refuse if any target is still locked.
6. **clear the JSP cache**: remove `<tomcatDir>/work/Catalina/localhost/<webappName>`, as the vendor's readme requires; Tomcat compiles the pages again on first use.
7. **start**: start the service, the companion PostgreSQL service first when the host has one.
8. **wait**: poll `<baseUrl>/rest_v2/serverInfo` until the server answers, capped.
9. **keep the undo** (step `promote-undo`): the snapshot, with a record of every file the hotfix wrote or deleted (`undo.json`), becomes `undo/` in the home, replacing the previous one; write the package's files as the hotfix's baseline; remove the staging directory. Before 0.6 this step wrote a ledger entry.

A failed or cancelled apply is put back from its own snapshot and leaves `undo/` as it was, so the previous apply can still be undone.

### How the package is read

- The webapp archive (`jasperserver-pro.zip`) lands under `webapps/<webappName>/`, the installer archive (`js-install.zip`) under the installation, which is where the vendor readme says to extract them.
- A file already on the server is replaced, one that is not is added, and the readme's deleted list plus its "Important" globs are deleted. jrs-hotfix never deletes a file the package itself installs, and never a file the site added that only a pattern matches.
- Everything is snapshotted, so a rollback of the latest apply puts the previous files back one by one, instead of the readme's "copy your backup of the webapp over the top".
- The readme's manual steps (SQL for particular databases, properties to add, settings to apply again in files the package overwrites) are carried as they are, every line: `verify` prints them, the plan shows the first lines of each section, and the run prints them again at the end and saves them to `runs/<runId>/notes.txt`. **jrs-hotfix runs none of them.**

### Settings files keep this server's values

The installer writes values for one server into four properties files of the webapp: `WEB-INF/js.quartz.properties`, `WEB-INF/js.jdbc.properties`, `WEB-INF/classes/hibernate.properties` and `WEB-INF/classes/keystore.init.properties`. When a package ships one of them and the server's file holds other values, jrs-hotfix installs the package's file with the server's values: a key both have keeps the server's value, a key only the package has is taken from the package, and a key only the server has is carried over under a comment at the end. The plan names the keys, never the values. Where a fix depends on the package's value of a kept key, set it by hand. The server's comments are not carried; the file as it was is in the snapshot.

`META-INF/context.xml` and the `META-INF/*-jdbc.xml` files hold the database connection the installer wrote. When a package ships one and the server has it, the server's file stays: it is not snapshotted, staged or swapped, and the undo record does not list it. If the package's copy differs, the plan and `notes.txt` show it, so that what the hotfix changed can be carried over by hand.

Every other `.xml` and `.properties` file the package ships is replaced, and the plan names the ones in the webapp: settings you changed in them must be applied again. That is so on a server without a baseline; with one, see [Customized servers](#customized-servers).

### Superseded libraries

A library under `WEB-INF/lib` that is an older version of one the package brings, and that the readme's lists do not name, is deleted as superseded when a baseline or the latest apply's undo record knows it as the vendor's: a library the hotfix before brought (when jrs-hotfix applied it), one a hotfix baseline lists, or the release's. A library left by a hotfix two or more back, or by one applied by hand, is known only when a baseline lists it. The plan lists them under their own heading, they go into the snapshot, and a rollback puts them back; `--keep-superseded` leaves them, and the choice is stored with the run so a rebuilt plan keeps it.

A library nothing knows may be the site's own: it is reported and left, with one exception. When such a library is a **web fragment** (it holds `META-INF/web-fragment.xml`, as `log4j-jakarta-web` does), leaving it beside the newer one makes Tomcat refuse to deploy the whole webapp (`More than one fragment with the name [log4j] was found`), so `apply` and `verify` refuse with exit 2 and say what to do: `baseline add` the hotfix that brought it, and it is deleted as superseded; or remove it by hand if it is the site's.

This came from a field test of 0.3.0: the package of 2026-07-30 brings log4j 2.25.4 and its readme deletes the release's 2.24.3, but the 2.25.3 that the hotfix before it brought is named in no list, so it stayed beside 2.25.4 and the server would not start ([v0.3.1](https://github.com/robertgorsuch/jrs-hotfix/blob/main/docs/releases/v0.3.1.md)).

---

## What is installed

```bash
jrs-hotfix list
```

```
on this server: 10.0.0 PRO, build 20260730_0457
can be undone:  JRSHF-10.0.0-20260730-0457, applied 2026-10-01T14:02:11Z by run 20261001-140211-a3f
```

The second line is `can be undone:  nothing` when no apply is left to undo. The menu's entry 5, "Show the installed build", runs the same command.

The hotfix packages are cumulative, so the build the webapp states about itself (`WEB-INF/internal/jasperserver-pro.properties`) is the hotfix level of the files on disk, whoever put them there: jrs-hotfix, an operator following the readme, or a redeploy. jrs-hotfix keeps no list of hotfixes beside it. `apply` and `verify` compare the package's build with it:

| The webapp states | Result |
|---|---|
| the package's build | refused, exit 2: `<id> is already installed (the webapp states build <b>)` |
| a newer build than the package's | refused, exit 2: applying the package would take the server back. Taking it back is what `rollback` is for |
| an older build | the package applies |
| no build | a warning; a package whose files are all in place already, with nothing left to delete, is refused with exit 2, because the outage would change nothing |

A hotfix applied by hand, or a webapp redeployed from a WAR, needs nothing from jrs-hotfix: the server is simply at the build it states, and the next package is judged against that. (Before 0.6, a ledger kept beside the server had to be told with `record` and `forget`; both commands are gone.)

`jrs-hotfix verify <package.zip>` on the hotfix the latest apply installed says which of its files were merged and which were kept.

---

## Rolling the latest hotfix back

```bash
jrs-hotfix list
jrs-hotfix rollback --plan
jrs-hotfix rollback
```

There is one level of undo: the latest apply. `rollback` takes no id; its plan names the hotfix it undoes. It restores the snapshot kept in `undo/`: replaced files come back exactly as they were, files the hotfix added are removed, and files it deleted are restored. The files as they are before the rollback go into the run's own snapshot, `runs/<runId>/pre-rollback-<id>/`, first. The last step (`discard-undo`) deletes `undo/`.

- **Refused when the server changed since the apply.** Before the service is stopped, every file is checked against what the apply left. If the server changed since (a redeploy, a file edited by hand, a file the hotfix deleted that is back), the rollback is refused with exit 2 and names the files: `N file(s) changed since <id> was applied: …`. The files the hotfix replaced are still under `undo/payload/` in the home for whoever puts the server back by hand.
- **One level only.** The undo is used up by the rollback and replaced by the next apply: after either, the hotfix before cannot be taken out with jrs-hotfix, and `rollback` says there is nothing to undo. A hotfix applied by hand has no undo. Older states are a backup's job. (Before 0.6, `rollback <id>` took any hotfix and `--cascade` took out the later ones first; both are gone.)
- An apply that fails and is undone leaves the previous undo as it was.
- The restore is per file and idempotent, so a crash mid-restore resumes cleanly. The JSP cache is cleared after it, as after a swap.
- A merged file (customized servers) is restored byte for byte from the snapshot, like every other file.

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

### Scan, and verify against the site

```bash
jrs-hotfix scan
jrs-hotfix verify /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip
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

`verify <package.zip>`, whenever a baseline fits, adds what the package would meet here, under `against this site (N files under the webapp)`: a table of the files where the package meets the site's changes (only the site changed it, so it is kept; both changed it, a collision; or the installer wrote it), with each file's class and what the apply would do, and then the counts of the files only the vendor changed (replaced), the new ones and the ones already as the package has them. It takes `--war <file.war>` to judge a WAR instead of the server. Without a baseline, `verify` prints what it always did. (Before 0.6 this was `scan --package`; `scan` no longer takes `--package`.) When the package changes a file under `samples/externalAuth-sample-config`, a warning names each deployed external-authentication file and each sample the package changed: those changes are ported by hand.

### Apply with a merge

With a baseline that fits, `apply` no longer replaces what the site changed. It first prepares a merge (or you prepare one ahead of the outage), which decides every file the package ships under the webapp:

| The file | What happens |
|---|---|
| only the vendor changed it, or it is new | the package's copy lands |
| only the site changed it | it is kept: not written, not snapshotted, listed in the undo record as kept |
| both changed a properties file | merged by key: the vendor's value where only the vendor changed a key, the site's where only the site did |
| both changed a page | merged by line |
| both changed an XML file under `WEB-INF` | merged by line, then checked, and always confirmed by you |
| both changed a script, a stylesheet or a binary file | the package's copy lands and the plan lists the file, so that you carry the change over by hand; or `merge resolve <mergeId> <path> --mine` keeps the site's copy, and the hotfix's change in that file is skipped (0.5.0) |
| the installer wrote it | properties keep this server's values; `context.xml` and the `*-jdbc.xml` files stay |
| the site added it and a pattern of the readme would delete it | it stays: only a file a baseline or an earlier hotfix knows is the vendor's leftover |

A key, or a line, that both sides changed differently is a **conflict**. For a properties key the rule is `--on-conflict` (or the setting `merge.onConflict`): `ask` leaves the file for you, `mine` and `theirs` take one side and write the other beside it as a comment, `fail` is `ask` with exit 2. The default is `ask` at a terminal and `fail` otherwise: neither side wins silently. Two changes on neighbouring lines of a page or an XML file count as a conflict too.

```bash
jrs-hotfix merge prepare /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip   # ahead of the outage
jrs-hotfix merge list                                          # every merge in the home
jrs-hotfix merge status <mergeId>                              # every file and its state; exit 0 when none waits
jrs-hotfix merge show <mergeId> <path>                         # what the site changed, what the hotfix changed
jrs-hotfix merge resolve <mergeId> <path> --merged [<file>]    # install the merged text
jrs-hotfix merge resolve <mergeId> <path> --mine | --theirs    # keep the server's file, or take the hotfix's (a script, stylesheet or binary file too)
jrs-hotfix apply /tmp/hotfix_JRSPro10.0.0_cumulative_20260730_0457.zip --merge <mergeId>
```

While a file waits for you, `apply` refuses with exit 2 and nothing on the server is touched. The workspace is `merges/<mergeId>/` in the home; `--merged` takes its `files/<path>/merged`, which you edit with your own editor, or the file you name. It is refused while it holds a conflict marker, and an XML file must be well-formed, define no bean, filter, servlet or listener twice (beyond the count the vendor's own file has), and neither bring back a bean the site removed nor lose one the site added. The three sides are plain files under `files/<path>/` (`base`, `mine`, `theirs`), so any merge tool can be pointed at them.

The merged files are staged, swapped, snapshotted and rolled back like every other file. The plan is built from the package and the merge alone: a file edited on the server after the merge was prepared stops the apply (exit 2, `changed since the merge was prepared`), and a run that was interrupted resumes with the same merged files. `verify` on the hotfix the latest apply installed says which files were merged and which were kept.

`jrs-hotfix runs prune` removes hotfix baselines older than the newest two and merges other than the one the latest apply was made with.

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
- A WAR has no undo: `apply --war` leaves the home's `undo/` alone. The server that deploys the output states the hotfix's build like any other, and nothing needs to be done there.

---

See also: [[Diagnostics and Troubleshooting]] for what to do after a non-zero exit.
