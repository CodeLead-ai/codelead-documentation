---
title: codelead modernize answer
description: Record the answers that the stages of the modernization program need, accept the pins or the rebuild as they stand, or answer the question a run waits on.
kind: reference
area: cli
date: 2026-12-11
---

# codelead modernize answer

**Applies to:** CodeLead 0.1 and later

`codelead modernize answer` records the answers that the stages of the [modernization program](../modernization/the-program.md) need. They say where to make the rebuild, from which template and for which framework. They also say what to do with the accounts, the database, the pins' own database and some security findings. The command runs nothing.

## Name

`codelead modernize answer` - Records answers for the program; nothing is run.

## Synopsis

```console
codelead modernize answer <KEY=VALUE>...
codelead modernize answer --question <ID> <VALUE>
codelead modernize answer -h|--help
```

## Description

Some decisions only a person can make. A stage that needs one waits, and its problem names the answer to give. You give it with `answer`, then run the line that the problem names, often [`codelead modernize next`](codelead-modernize-next.md).

The program takes twenty-two keys, from one table:

| Key | Kind | Values | Default | When it is needed |
|---|---|---|---|---|
| `rebuildFolder` | stored | A folder | `../<folder>-rebuild` | Always. A new or empty folder beside the old application. |
| `template` | stored | A template name or path | `dotnet-next-shadcn` | Always. |
| `framework` | stored | `net10.0` or `net8.0` | The template's | Optional. |
| `identity` | stored | `keep` or `drop` | None | When the old application signs users in. |
| `database` | stored | A connection string's name, or `sample-seed` | None | When the old application reaches a database. |
| `pinsDatabase` | stored | `done`, `env:<NAME>`, or the path of a copy of the database file | None | When the database pins need a database on a server. |
| `security` | stored | `fix-none`, `fix-all` or `decided` | None | When security findings wait for a person in the Upgrade in place stage. It covers the findings without a decision of their own. |
| `securityFix` | finding | A finding's id, such as `S-004` | | To fix one of those findings on purpose. See [Decide one finding](#decide-one-finding). |
| `securityOpen` | finding | A finding's id | | To leave one of those findings open. See [Decide one finding](#decide-one-finding). |
| `dataAccess` | stored | `port` or `same-library` | `port` for an old application on Entity Framework 6 | When you want the rebuild to reference the old data library instead of porting it to EF Core. |
| `rebuildModels` | `source`: act; `keep`: stored | `source` or `keep` | | When the rebuild's model settings differ from the old application's. Refused while Initialize the rebuild or Build and verify runs. |
| `sampleSeed` | stored | `make`, `copy` or `mine` | | With `database=sample-seed`, when the old application keeps no SQL script for its database. |
| `blockedParts` | stored | `go-on` | | When parts of the rebuild wait on what only a person can give, and you want the rest built. |
| `rebuildStart` | stored | `yes` | | Only while Build and verify waits for your go-ahead. It starts that one run. |
| `rebuildParts` | setting | A whole number from 1 to 500, or `all` | `all` | At any time. See [Set Build and verify's limits](#set-build-and-verifys-limits). |
| `rebuildHours` | setting | Hours from 0.25 (15 minutes) to 168, or `none` | `8` | At any time. |
| `rebuildCost` | setting | `0` for free work only, 1 to 1000 dollars, or `none` | `20` | At any time. |
| `rebuildStronger` | setting | `source`, `none`, or `<provider>:<model>` | `source` when the old application has a repair model | At any time. See [Set Build and verify's stronger model](#set-build-and-verifys-stronger-model). |
| `rebuildApproveUnattended` | setting | `on` or `off` | `off` | At any time. Whether a run that nobody attends approves the rebuild's dependency list by itself. |
| `rebuildDependencies` | stored | `approve:<hash>` | | When Build and verify waits for the dependency list's approval. Its card gives the hash. Build and verify's next start takes it once. |
| `undraftedRecordings` | stored | `draft` or `leave-out` | | Only while the Recordings step or Initialize the rebuild waits, and its card names recordings that are not read together with the two answers. `leave-out` is kept until the rebuild is made. |
| `noRecordings` | stored | `go-on` | | Only while the Recordings step waits, and its card names this answer. The next `continue` takes it once. |
| `mixedSignIn` | stored | `go-on` | | Only while the Recordings step or Initialize the rebuild waits, and its card names journeys that are left out for the way they sign in. It is kept until the rebuild is made. |
| `pins` | act | `enough` | | Only while the Pin stage waits or failed. |
| `rebuild` | act | `enough` | | Only while the Rebuild stage waits or failed. |
| `rebuildChanges` | act | `commit` or `leave` | | Only while the card of Build and verify asks about changes CodeLead has no record of making in the rebuild folder. Given alone. |
| `rebuildGoOn` | act | `commit-failed` or `commits-off` | | Only while the card of Build and verify asks about the run's commits: CodeLead could not save the run's work as a commit, or the run is set not to. Given alone. |
| `gateSetAside` | act | a reason | | Only while a stage waits or failed on a gate entry that could not be started, or that failed before any change. |

- **A stored answer** is kept under `answers` in `.codelead/modernization.json`. You can give it at any time, whatever stage waits. A stage reads it when it runs.
- **An act** acts on its stage, and is never kept. At any other time, it is refused.
  - `pins=enough` marks the Pin stage `done` with the coverage as it stands, and you go on.
  - `rebuildChanges=commit` or `rebuildChanges=leave` answers the rebuild run's ask about changes CodeLead has no record of making. Nothing is committed by the answer itself. The run takes it at its next part, or the next run takes it before its first part. When the stage reads `running` but no run is alive behind it, the words say that the next run takes it. `commit` commits exactly the files the ask showed when you answered, as they are then, and the parts that waited on them are checked again. A change made after the ask is not committed: it stays an open ask. `leave` keeps them as they are, and those parts are set aside for the rest of the run. The ask leaves the card at once.
  - `rebuildGoOn=commit-failed` or `rebuildGoOn=commits-off` is **Let the run go on**, for the rebuild run's ask of that kind. Nothing changes. The ask is not raised again in that run, and its parts are set aside with the reason. The next run checks them again.
  - `rebuild=enough` marks the Rebuild stage `done` with what is built, and you go on to the audit pack. The program's evidence record of the answer keeps what the stage waited for. The audit pack then lists each part that is not accepted, with the plan's reason. See [The rebuild as it stands](../modernization/audit-pack.md#the-rebuild-as-it-stands).
  - `gateSetAside=<reason>` sets aside, for the next run of that stage, the gate entry that its problem names. The stage's gate runs without it. The landing's evidence record keeps your reason, and the entry stays declared for later landings. For example: `codelead modernize answer gateSetAside=the scan runs on the release machine`, then `codelead modernize run in-place`.
- **A decision on one finding** (`securityFix`, `securityOpen`) is kept on the Transform in place stage. You can give it at any time, except while that stage runs. See [Decide one finding](#decide-one-finding).
- **A setting** (`rebuildParts`, `rebuildHours`, `rebuildCost`, `rebuildStronger`, `rebuildApproveUnattended`) is written in the rebuild's settings. See [Set Build and verify's limits](#set-build-and-verifys-limits).

What the values mean:

- `identity=keep`: the new API keeps the accounts, with ASP.NET Core Identity over the old user tables. No part of the rebuild's plan builds the directory that checks a password outside Development and the tests. The plan says so in a note, and a person adds it. `identity=drop`: the rebuild has no sign-in, and the account features are dropped.
- `database=<name>`: the name of the connection string that the new API reads. The string itself stays out of the repository. `database=sample-seed`: the new API starts on a sample database, reset before every journey.
- `pinsDatabase=done`: you wrote the connection in the pins' git-ignored connections file. `env:<NAME>`: an environment variable holds it. See [Pins](../modernization/pins.md#the-pins-own-database).
- `security=decided`: you waived or fixed each finding yourself. `fix-all`: the stage fixes them all. `fix-none`: they stay open. Each covers only the findings without a decision of their own. See [Waive a security finding](../how-to/waive-a-security-finding.md).
- `dataAccess=port`: the rebuild ports the data access to EF Core inside the new API. `same-library`: the new API references the old data library. The Initialize the rebuild stage writes it into the manifest. See [The data access](../modernization/rebuild.md#the-data-access).
- `database=<name>` given after the rebuild was made: the next run of Initialize the rebuild writes it into the rebuild's manifest as its database decision. It takes CodeLead's sample reset out of the run profile, and commits the manifest alone.
- `sampleSeed=make`: CodeLead writes the sample database's scripts from the schema read from the code, with made-up rows, and the rebuild uses them. `copy`: CodeLead's schema, and the rows of the pins' SQLite copy of the old database, in a git-ignored file that is never committed. `mine`: you put `schema.sql` and `seed.sql` in the API project's `SampleSeed` folder yourself. See [The sample database's scripts](../extension/modernize-wizard.md#the-sample-databases-scripts).
- `blockedParts=go-on`: the rebuild builds the parts that do not wait on what only a person can give. See [The rebuild's own ground](../extension/modernize-wizard.md#the-rebuilds-own-ground).
- `undraftedRecordings=draft`: the next [`codelead modernize continue`](codelead-modernize-continue.md#a-recording-that-is-not-drafted) drafts the recordings that have no draft, then goes on. `leave-out`: it goes on without them, and the rebuild does not read them. Initialize the rebuild takes the same answers. The answer is kept with the recordings it is for, for example `draft:3f0c9a1b2d4e`. When they changed since, it is not used.
- `noRecordings=go-on`: the next [`codelead modernize continue`](codelead-modernize-continue.md#no-recording-at-all) goes on though no journey was recorded by a person. When a journey was recorded since, the answer is not used.
- `mixedSignIn=go-on`: the next [`codelead modernize continue`](codelead-modernize-continue.md#a-recording-that-signs-in-another-way) goes on though journeys are left out for the way they sign in. Initialize the rebuild goes on too, for the same journeys. When both steps wait for different journeys, the short answer is refused. Give the whole answer of the card, for example `mixedSignIn=go-on:3f0c9a1b2d4e`. When what is left out changed since, the answer is not used.
- `rebuildApproveUnattended=on`: a run that nobody attends approves the rebuild's [dependency list](codelead-rebuild-dependencies.md) by itself, when the list is not approved or changed since. Its notes and its summary say so. `off`: such a run does not start until a person approves the list. Before the rebuild exists, the answer is kept, and Initialize the rebuild writes it. After that, it is written into the rebuild's manifest as `run.dependencies.approveUnattended`.
- `rebuildDependencies=approve:<hash>`: you approve the dependency list as Build and verify's card shows it, in your name. The next start of Build and verify takes the answer once. When the list changed since the card, the hash no longer matches, and you are asked again. See [The rebuild's own ground](../extension/modernize-wizard.md#the-rebuilds-own-ground).
- `rebuildModels=source`: the rebuild's `.codelead/config.json` gets the old application's model settings now: its providers, roles, repair role and privacy settings. The keys' variables go from the old application's `.env` into the rebuild's git-ignored `.env`. No value is shown. When the rebuild's configuration had no other change, CodeLead commits it alone. The answer is never kept. `rebuildModels=keep`: the rebuild keeps its own settings, and the check before its stages does not ask again. See [The check before the rebuild's stages](../extension/modernize-wizard.md#the-check-before-the-rebuilds-stages).

> [!NOTE]
> **New to this?** `identity` and `database` are the same decisions that [`codelead rebuild init`](codelead-rebuild-init.md) asks for with `--identity` and `--database`. The program keeps them in its state file, so that you give them once.

> [!TIP]
> **For experienced users:** a wrong key or a wrong value is refused, and nothing is recorded. The refusal of an unknown key lists all nine. A connection string is never an answer, because the shell keeps the command line in its history.

### Set Build and verify's limits

Use the parts and hours limits to control how much work the run takes on. The cost limit controls how much it can spend on paid calls. You can set all three together.

```console
codelead modernize answer rebuildParts=all rebuildHours=36 rebuildCost=25
```

<!-- described, not captured -->
```output
Build and verify's limits are now: all parts, 36 hours, $25 in paid calls. A run going on takes them at its next part.
Saved in the rebuild's settings, and committed alone (…), with this machine's git user.
File: docs/codelead/rebuild/rebuild.json.
```

The last line names the settings' file, for a reader of the terminal.

- **You can set them at any time.** The run reads them before its next part. Once it switches to free work only, spending can resume only in a new run.
- **They go in a command of their own.** With another answer, the command is refused.
- **`rebuildCost=0` allows [free work only](codelead-rebuild-run.md#the-limits).** The run can judge parts again, finish saved checks and use local models. Reaching a spending limit has the same effect. When only paid steps remain, the run names the next one and waits for you to start a new run.
- **`all` and `none` mean no limit.** `rebuildCost=none` removes the spending limit. `rebuildHours=none` removes the time limit.
- **Hours are kept as minutes.** `rebuildHours=1.5` is 90 minutes.
- **Before the rebuild exists**, the limits are kept with the answers. Initialize the rebuild writes them into the rebuild's settings. This is how an unattended program gets its limits for its whole run.
- **After it exists**, CodeLead writes them in the rebuild's manifest. With no run going on, it commits that file alone, when it had no other change. With a run going on, it only writes the file, and the run's next commit takes it.

A wrong value is refused with its words, such as `rebuildParts=0: a whole number of parts from 1 to 500, or all`. Nothing is recorded then.

In the [Modernize wizard](../extension/modernize-wizard.md#build-and-verifys-limits), the limits are a panel on the card, so you do not type this.

### Set Build and verify's stronger model

The stronger model takes over a part that the first model cannot finish. You choose it with one answer:

```console
codelead modernize answer rebuildStronger=source
```

<!-- described, not captured -->
```output
Build and verify's stronger model is now remote-provider big-model (the old application's repair model). A run going on takes it at its next part.
Saved in the rebuild's settings, and committed alone (…), with this machine's git user.
File: docs/codelead/rebuild/rebuild.json.
```

- **`source`** is the old application's repair model. It is refused when the old application has none.
- **`<provider>:<model>`** is another model. The provider must be one of the rebuild's settings or the old application's. CodeLead splits the value at the first colon, because a model's name may hold one. The answer checks the form and the provider only. The next check before the stage asks the provider whether it lists the model.
- **`none`** means no stronger model. A part that the first model cannot finish waits for you, and so does every part that needs it. CodeLead keeps this answer, so it does not ask again. It takes only the stronger model and its intervention out of `run.models`. Keys you wrote there yourself, such as `compose` or `escalate`, stay, and a line names them:

```output
No stronger model. A run going on takes this at its next part.
Saved in the rebuild's settings, and committed alone (…), with this machine's git user.
Taken out of the rebuild's model ladder: its stronger model (repair) and its intervention (intervene). Kept as written: compose, escalate. So the ladder stays on, with no stronger model: a part the first model cannot finish is taken again on the first model that compose names (its tries, then one intervention), then left for you.
```

The answer goes with the limits, or alone, never with other answers. Before the rebuild exists, it is kept with the answers, and Initialize the rebuild writes it into the rebuild's settings. After that, CodeLead writes it in the manifest, as `run.models`, and commits that file alone, as it does the limits. When the model's provider is not in the rebuild's settings yet, CodeLead adds it. It copies the provider's key from the old application's `.env` into the rebuild's git-ignored `.env`. No value is ever shown.

A key is never an answer. When a provider's key is not set, set it on the Settings page of the extension, then choose again.

### Decide one finding

The Transform in place stage can wait on security findings whose fix changes who may do what. You can decide them all at once with `security=…`, or each one on its own:

| You want | The command | What happens |
|---|---|---|
| To fix it on purpose | `codelead modernize answer securityFix=S-004` | The stage's next run fixes it (a model call). In approve mode, the landing asks you first. |
| To leave it open | `codelead modernize answer securityOpen=S-004` | The stage does not change it. The audit pack lists it as open. |
| To waive it, with a reason | [`codelead modernize waive`](codelead-modernize-waive.md) `S-004 --reason <WHY>` | The stage never changes it. The audit pack lists it as waived, with your reason. |

In the [Modernize wizard](../extension/modernize-wizard.md#security-decisions), each finding is a row with these three choices as buttons.

- **Several at once:** give a pair for each, such as `securityFix=S-005 securityOpen=S-006`, or several ids with commas, such as `securityFix=S-005,S-009`.
- **Change it:** give the same finding the other choice. For example, `securityOpen=S-004` after `securityFix=S-004`. You can change it until the stage runs with it. A waiver takes the place of a fix or an open. Taking a waiver back is not built.
- **With the answer for all of them:** a finding's own decision wins over `security=…`, for that finding. For example, `securityOpen=S-003` with `security=fix-all` fixes every other finding, never S-003. A waived finding is never fixed by either.
- **When each one has a decision:** the stage goes on at its next run. It fixes those marked fix, leaves the open ones, and never touches a waived one. The command's last line says `Every security decision is made. Then: codelead modernize run in-place.`

The command refuses, records nothing, and exits with code 2, for:

- an id that the security report does not hold;
- a finding that is not a person's decision. The stage fixes such a finding by itself, or another transform closes it;
- a waived finding: `the waiver stays as it is, because taking a waiver back is not built`;
- a finding that the stage fixed already;
- two decisions for the same finding in one command;
- an id that names another finding than the card's row, because the security report was written again since;
- any of them while Transform in place is running.

One refused decision refuses the whole command, so that nothing is half recorded.

### Answer a question that a run asks

A run can also wait in the middle of a stage, for example on `Apply this patch? [Y/n]` before a landing. While it waits, the question is in `.codelead/question.json`, with its own id. [`codelead modernize status`](codelead-modernize-status.md) shows it too, under the stage that reads `waiting for you`.

You can answer it from any terminal, and another process, such as a page, can answer it the same way:

```console
codelead modernize answer --question <ID> <VALUE>
```

- `<ID>` is the question's id, such as `q-20261207T003941Z-4f2a9c`. A late answer can never answer another question, because each question has a new id.
- `<VALUE>` is one of the question's answers: `y` or `n` for a yes-or-no question, or an option's number for a choice. The label works too, such as `yes`.
- The waiting run takes the answer within a second and goes on. A line typed in the run's own terminal still answers too: the first answer wins.
- Nothing is chosen for you. A step that is hard to undo always needs your explicit answer.

The command can refuse. Then it writes nothing, and its exit code is 2. It refuses when the question is no longer open, when its run ended, or when the value is not one of the answers. See [The open question](../reference/modernization-state-file.md#the-open-question).

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 2. See [Licence and plans](../concepts/licence-and-plans.md).

## Arguments

- **`<KEY=VALUE>...`**

  One or more `key=value` pairs, separated by spaces. The keys are `rebuildFolder`, `template`, `framework`, `identity`, `database`, `pinsDatabase`, `security`, `securityFix`, `securityOpen`, `dataAccess`, `rebuildModels`, `pins`, `rebuild` and `gateSetAside`.

- **`<VALUE>`**

  With `--question`: the answer to that question.

## Options

- **`--question <ID>`**

  Answers the question that a run waits on, by its id. The run takes the answer and goes on. Saved answers (`key=value`) go in a command of their own.

## Examples

- Keep the accounts and start the rebuild on a sample database:

  ```console
  codelead modernize answer identity=keep database=sample-seed
  ```

  ```output
  Answers recorded: identity=keep, database=sample-seed.
  ```

- Record that you decided each security finding yourself. When a stage waits, the last line names how it goes on:

  ```console
  codelead modernize answer security=decided
  ```

  <!-- described, not captured -->
  ```output
  Answers recorded: security=decided.
  Then: codelead modernize run in-place (Transform in place waits).
  ```

- Four security findings wait, and S-004 is waived already. Decide two more on their own, one to fix and one to leave open. The last line says which ones still wait:

  ```console
  codelead modernize answer securityFix=S-005 securityOpen=S-006
  ```

  ```output
  S-005 (Edit accepts a write without [Authorize]): will be fixed at the next run of Transform in place (a model call; in approve mode the landing asks you first).
  S-006 (Delete accepts a write without [Authorize]): left open; the stage does not change it, and the audit pack lists it as open.
  Still waiting for your decision: S-007 (1 of 4). Decide each on its row, or answer for all of them at once (codelead modernize answer security=fix-none or security=fix-all).
  ```

- Ask to fix a finding that you waived. CodeLead refuses, and the waiver stays:

  ```console
  codelead modernize answer securityFix=S-004
  ```

  <!-- described, not captured -->
  ```output
  Refused: S-004 is waived (guests may place orders by design; <your git name>, 2026-12-09): the waiver stays as it is, because taking a waiver back is not built. Nothing was recorded.
  ```

- Accept the pins before the Pin stage ran. CodeLead refuses, records nothing, and the exit code is 2:

  ```console
  codelead modernize answer pins=enough
  ```

  ```output
  Refused: pins=enough: Pin the contracts (pins) has not run (it is pending): pins=enough is taken only while the stage waits for you or failed; run it first (codelead modernize run pins), then answer again if you choose. Nothing was recorded.
  ```

- Go on with what is built while the Rebuild stage waits for you. The stage ends `done`, and the last line names how the program goes on:

  ```console
  codelead modernize answer rebuild=enough
  ```

  <!-- described, not captured -->
  ```output
  Build and verify: done. The rebuild: accepted by the person with what is built (it waited: The rebuild waits for you: <the reason>).
  Then: codelead modernize next.
  ```

- Give a value that the key does not take:

  ```console
  codelead modernize answer security=maybe
  ```

  ```output
  Refused: security=maybe: fix-none (the findings that change who may do what stay open), fix-all (the in-place stage fixes them too) or decided (you waived or fixed each yourself). Nothing was recorded.
  ```

- Answer the question that Transform in place waits on. Its id is in `codelead modernize status`:

  ```console
  codelead modernize answer --question q-20261207T003941Z-4f2a9c y
  ```

  <!-- described, not captured -->
  ```output
  Answered: Apply this patch? y (Yes). The run that asked it (Transform in place) takes the answer within a second (question q-20261207T003941Z-4f2a9c).
  ```

  The run's own terminal then shows `Answered by codelead modernize answer --question: y.`, and the stage goes on.

- Answer a question that was answered already. CodeLead refuses, and nothing changes:

  ```console
  codelead modernize answer --question q-20261207T003000Z-abcdef y
  ```

  <!-- described, not captured -->
  ```output
  Refused: that question is no longer open: q-20261207T003000Z-abcdef (the open question is q-20261207T003941Z-4f2a9c: "Apply this patch?"). Nothing was answered.
  ```

- Give a value that is not one of the answers:

  ```console
  codelead modernize answer --question q-20261207T003941Z-4f2a9c maybe
  ```

  <!-- described, not captured -->
  ```output
  Refused: maybe is not an answer to the question q-20261207T003941Z-4f2a9c ("Apply this patch?"): y (Yes, recommended), n (No). Nothing was answered.
  ```

- Give a key that the program does not take. The refusal lists every pair that it takes:

  ```console
  codelead modernize answer nonsense=1
  ```

  <!-- described, not captured -->
  ```output
  Refused: nonsense: not an answer the program takes (rebuildFolder=<folder>, template=<name|path>, framework=net10.0|net8.0, identity=keep|drop, database=<connection name>|sample-seed, pinsDatabase=done|env:<NAME>|<copy's path>, security=fix-none|fix-all|decided, securityFix=<finding id>, securityOpen=<finding id>, dataAccess=port|same-library, rebuildModels=source|keep, pins=enough, rebuild=enough, gateSetAside=<reason>). Nothing was recorded.
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The answers were recorded, the pins or the rebuild were accepted, or the answer to a question was given to the run that waits on it. |
| `2` | The folder does not have the Pro plan, or a key or a value was refused, or an act came while its stage neither waits nor failed, or a decision on one finding was refused. Or, with `--question`: the question is no longer open, its run ended, or the value is not one of its answers. Nothing was recorded. |

## Files

`answer` writes the stored answers into `.codelead/modernization.json`. `pins=enough` writes the Pin stage's status and the time of the acceptance. `rebuild=enough` writes the Rebuild stage's status, and an evidence record that keeps what the stage waited for. See [Modernization state file](../reference/modernization-state-file.md#answers).

`answer --question` reads `.codelead/question.json` and writes `.codelead/question-answer.json`, which the waiting run takes and removes. See [The open question](../reference/modernization-state-file.md#the-open-question).

`securityFix` and `securityOpen` read the security report, `docs/codelead/dossier/security-exposure.json`, and write the decision into the Transform in place stage's `securityDecisions`, with its card brought up to date. See [A stage's card details](../reference/modernization-state-file.md#a-stages-card-details).

## See also

- [`codelead modernize`](codelead-modernize.md)
- [`codelead modernize waive`](codelead-modernize-waive.md): waive one security finding with your reason.
- [`codelead modernize status`](codelead-modernize-status.md): see the answers.
- [`codelead rebuild init`](codelead-rebuild-init.md): the stage that uses the rebuild's answers.
- [Waive a security finding](../how-to/waive-a-security-finding.md): the `security` answer.
- [The modernization program](../modernization/the-program.md)
- [Rebuild manifest](../reference/rebuild-manifest.md): where the answers end up.
