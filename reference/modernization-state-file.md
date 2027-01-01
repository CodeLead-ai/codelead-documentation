---
title: Modernization state file
description: The format of .codelead/modernization.json, codelead.modernization/1 - the application, the mode, the answers, the eight stages with their statuses, problems and coverage, the fields of a skipped stage, and the open question a run waits on.
kind: reference
area: reference
date: 2026-12-19
---

# Modernization state file

**Applies to:** CodeLead 0.1 and later

`.codelead/modernization.json` holds the state of the [modernization program](../modernization/the-program.md) of one old application. It lists the eight stages and the status of each. It keeps the problem of a stage that failed or waits, and the answers that you gave. CodeLead writes it after every change of a stage. The extension's [Modernize wizard](../extension/modernize-wizard.md) reads it, and runs the commands that it names.

## The file

| Fact | Value |
|---|---|
| Path | `.codelead/modernization.json` in the old application's folder. |
| Schema | `codelead.modernization/1`. Required. |
| Written by | [`codelead modernize`](../cli/codelead-modernize.md) `start`, `next`, `run`, `continue`, `answer`, `skip` and `stop`, and the same commands of [`/modernize`](../chat-commands/modernize.md) in the chat. |
| Read by | `codelead modernize status`, every program command, and the wizard. |
| In git | No, ignored. It changes while a stage runs, and it says this machine's run. CodeLead adds it to `.codelead/.gitignore`. |
| Encoding | JSON, two spaces, its keys always in the same order, a newline at the end. |

CodeLead writes the file whole: first to a temporary file beside it, `.codelead/.modernization.json.<pid>.<random>.tmp`. It makes sure those bytes are on the disk, then it renames the file. A reader never sees half a file. Each writer reads the file again, changes only what it owns, and writes it back. A long stage never writes an old copy over an answer that you gave meanwhile.

After each write, CodeLead also keeps a **last good copy** of the file: `.codelead/modernization.json.last-good`, the same bytes. It is ignored by git too. CodeLead reads it only when the file itself cannot be read. See [A file that a stop damaged](#a-file-that-a-stop-damaged).

## A state file

The Basic Store sample after the Read and Observe stages. The Pin stage was stopped, then skipped by a person. The program is at the next stage:

<!-- described, not captured -->
```json
{
  "schema": "codelead.modernization/1",
  "application": {
    "root": ".",
    "webProject": "webapp",
    "kind": "aspnet-mvc",
    "baseUrl": "http://localhost:5080/"
  },
  "mode": "approve",
  "answers": {
    "rebuildFolder": "../basic-store-rebuild",
    "template": "dotnet-next-shadcn",
    "framework": "net10.0",
    "identity": "keep",
    "database": "sample-seed",
    "security": "fix-none"
  },
  "current": "in-place",
  "stages": [
    {
      "id": "read",
      "title": "Read the application",
      "status": "done",
      "command": "codelead modernize run read",
      "chat": "/modernize --run read",
      "startedAt": "2026-11-20T09:00:01.000Z",
      "finishedAt": "2026-11-20T09:04:12.000Z",
      "outputs": ["docs/codelead/dossier/DOSSIER.md", "docs/codelead/dossier/options.md"],
      "evidence": ["ev-20261120090412-k2m9qa"],
      "problem": null
    },
    {
      "id": "recordings",
      "title": "Record the journeys",
      "status": "done",
      "command": "codelead modernize run recordings",
      "chat": "/modernize --run recordings",
      "startedAt": null,
      "finishedAt": "2026-11-20T09:30:02.000Z",
      "outputs": [],
      "evidence": ["ev-20261120090413-p0x7rb", "ev-20261120093002-c4n8vd"],
      "problem": null
    },
    {
      "id": "pins",
      "title": "Pin the contracts",
      "status": "skipped",
      "command": "codelead modernize run pins",
      "chat": "/modernize --run pins",
      "startedAt": "2026-11-20T09:30:03.000Z",
      "finishedAt": "2026-11-20T10:15:00.000Z",
      "outputs": [],
      "evidence": ["ev-20261120094510-h3t6ma", "ev-20261120101500-s8d1wc"],
      "problem": null,
      "skippedBy": "person",
      "skipReason": "The pins wait for a copy of the database; the team goes on with the transforms first.",
      "skippedAt": "2026-11-20T10:15:00.000Z"
    },
    {
      "id": "in-place",
      "title": "Transform in place",
      "status": "pending",
      "command": "codelead modernize run in-place",
      "chat": "/modernize --run in-place",
      "startedAt": null,
      "finishedAt": null,
      "outputs": [],
      "evidence": [],
      "problem": null
    },
    …
  ],
  "updatedAt": "2026-11-20T10:15:00.000Z"
}
```

[`codelead modernize status`](../cli/codelead-modernize-status.md) prints the same state in words:

```output
The modernization program of webapp (aspnet-mvc), approve mode, at http://localhost:5080/; updated 2026-11-20T10:15:00.000Z.
  1. Read the application: done (09:00Z–09:04Z)
  2. Record the journeys: done
  3. Pin the contracts: skipped (09:30Z–10:15Z)
       Skipped by the person at 2026-11-20T10:15:00.000Z: The pins wait for a copy of the database; the team goes on with the transforms first.
  4. Transform in place: pending  ← the program is here
  5. Extract the model: pending
  6. Initialize the rebuild: pending
  7. Build and verify: pending
  8. Write the audit pack: pending
Answers: rebuildFolder=../basic-store-rebuild, template=dotnet-next-shadcn, framework=net10.0, identity=keep, database=sample-seed, security=fix-none.
Next: codelead modernize next (Transform in place)
```

The optional answers, here `security`, follow the five that the file always holds.

`codelead modernize status --json` prints the file as it is. One field is added: `"abandoned": true` on a `running` stage that no process runs (no live run lock is behind it, for example after a power loss). See [Statuses](#statuses). A `running` stage whose run may only be paused gets `quiet` instead, with `since` (its last heartbeat) and `words`. Nothing is certain yet: a start checks for one or two minutes first.

When a run has stopped, the Build and verify stage in `codelead modernize status --json` can also have `automaticRechecks`. It lists part IDs from earlier Reopen questions that the next run can check for free because the walk rules changed. You can leave those questions alone. The list is absent when no part qualifies or CodeLead cannot read the plan. The saved questions stay in the state file.

## Top-level keys

| Key | Type | What it holds |
|---|---|---|
| `schema` | string | `codelead.modernization/1`. |
| `application` | object | The old application. See [application](#application). |
| `mode` | `approve` or `unattended` | `approve`: CodeLead asks before it applies a change. `unattended`: it takes the recommended answer itself. `codelead modernize start --unattended` sets it. |
| `answers` | object | Your answers. See [Answers](#answers). |
| `current` | stage id | The stage that the program is at: the first stage that is not done or skipped, or the stage that failed or waits. |
| `stages` | list | The eight stages, always in the program's order. See [Stages](#stages). |
| `updatedAt` | string | When the file last changed, as an ISO time in UTC. |

## application

| Key | Type | What it holds |
|---|---|---|
| `root` | string | Always `"."`: the folder that holds `.codelead/`. |
| `webProject` | string or `null` | The old web project's name. |
| `kind` | string | The kind of application, such as `aspnet-mvc`, or `unknown`. |
| `baseUrl` | string or `null` | The address where the old application answers, from `--base` or the [run profile](run-profile.md#the-old-applications-run-profile). |
| `accounts` | list, optional | The roles that the read stage's Explorer signs in as, from `codelead modernize start --as` or `/modernize --run --as`. Each entry is `{ "role": "clerk", "account": "clerk@example.test" }`. It never holds a password: the stage reads each password when it runs, from `CODELEAD_WALK_PASSWORD_<ROLE>`, else from the file that `CODELEAD_WALK_CREDENTIALS` names. Absent when no `--as` was given. A later `--as` replaces the list. |

## Stages

The stages, in their fixed order:

| # | `id` | `title` | `command` | `chat` |
|---|---|---|---|---|
| 1 | `read` | Read the application | `codelead modernize run read` | `/modernize --run read` |
| 2 | `recordings` | Record the journeys | `codelead modernize run recordings` | `/modernize --run recordings` |
| 3 | `pins` | Pin the contracts | `codelead modernize run pins` | `/modernize --run pins` |
| 4 | `in-place` | Transform in place | `codelead modernize run in-place` | `/modernize --run in-place` |
| 5 | `model` | Extract the model | `codelead modernize run model` | `/modernize --run model` |
| 6 | `rebuild-init` | Initialize the rebuild | `codelead modernize run rebuild-init` | `/modernize --run rebuild-init` |
| 7 | `rebuild` | Build and verify | `codelead modernize run rebuild` | `/modernize --run rebuild` |
| 8 | `audit` | Write the audit pack | `codelead modernize run audit` | `/modernize --run audit` |

See [The eight stages](../modernization/the-eight-stages.md) for what each one does.

### The fields of a stage

| Key | Type | What it holds |
|---|---|---|
| `id` | string | The stage's id. |
| `title` | string | The stage's title. |
| `status` | string | See [Statuses](#statuses). |
| `command` | string | The line that runs the stage again in a terminal. |
| `chat` | string | The same line in the chat. |
| `startedAt` | string or `null` | When the stage last started. |
| `finishedAt` | string or `null` | When it last ended. |
| `outputs` | list of strings | The files that it wrote, relative to the folder, from all of its runs, each once. |
| `evidence` | list of strings | The ids of its [evidence records](evidence-record-format.md), in order. A stage that runs increments, such as the pins, lists theirs too. |
| `problem` | object or `null` | For a stage that failed or waits: what to do. See [The problem](#the-problem). |
| `coverage` | object | The Pin stage only, once it measured what the pins cover. See [The coverage of the pins](#the-coverage-of-the-pins). |
| `skippedBy` | `"person"` | Only on a stage that you skipped. See [A skipped stage](#a-skipped-stage). |
| `skipReason` | string | Only on a stage that you skipped: your reason. |
| `skippedAt` | string | Only on a stage that you skipped: when. |
| `interrupted` | object | Only on a stage that a stop interrupted, once the next run marked it failed: `at`, `words` (the one line, for example `Transform in place was interrupted on 2026-12-05 18:02Z: its process ended while it waited for your answer to 'Apply this patch?'.`), `question`, and the last safe point's `step` and `command` (`null` when there was none). Gone when the stage runs again. |
| `ways` | list | Only on a stage that you skipped: its one way on, **Run this stage now**. See [A skipped stage](#a-skipped-stage). |
| `gateSetAside` | object | Only while a gate entry that you set aside waits for the stage's next run: `entry` (its label), `reason` (your words), `at`. Gone when that run ends. See [Answers](#answers). |
| `details` | object | Only when the stage's last run left something its card needs. `security`, on the Transform in place stage: the security findings whose fix changes who may do what, a row each, with your decisions and the choices left. See [A stage's card details](#a-stages-card-details). `rebuild`, on the Build and verify stage: its last run's progress when the run ended. See [A rebuild run's progress](#a-rebuild-runs-progress). `rebuildGround.lastRun`, when the check before Build and verify stopped an attempt after a run: the run its card speaks of, with `startedAt`, `endedAt`, `minutes`, `accepted`, `landed`, `words`, `summary` and its `stopped`. `afterRun`, when a step after the run failed: its `step` and `words`. |
| `securityDecisions` | list | The Transform in place stage only, once you fixed or left open a single finding: what you decided for each one. Kept across the stage's runs. See [A stage's card details](#a-stages-card-details). |
| `progress` | object | Only on the Build and verify stage, during the run and the final checks that follow it. Gone when the stage ends. See [A rebuild run's progress](#a-rebuild-runs-progress). |
| `earlierRuns` | object | Only while the stage runs, when earlier runs left outputs or evidence: `outputs` and `evidence`, how many of each list, from its start, are earlier runs'. A run adds its own only when it ends, so while it runs, all of them are earlier runs'. Gone when the stage ends. |

`coverage`, `skippedBy`, `skipReason`, `skippedAt`, `ways`, `interrupted`, `gateSetAside`, `details`, `securityDecisions`, `progress` and `earlierRuns` are written only when they apply, after `problem`. A file without them stays the same, byte for byte.

### Statuses

| `status` | Meaning | What follows |
|---|---|---|
| `pending` | The stage has not run. | `codelead modernize next` runs it when its turn comes. |
| `running` | The stage runs now. | Wait, or stop it with `codelead modernize stop`. When no process runs it (a power loss, a killed process), `status` says `left running by a process that ended`, and `--json` adds `"abandoned": true`: run its `command` to run it again. |
| `waiting` | The stage waits for you: the recordings, an answer, a reason for the extraction gate, a security decision, the parts of a rebuild that the run cannot take on by itself. Your turn is not a failure. | Do what `problem.fix` says, then run `problem.retry`, or skip the stage. |
| `done` | The stage did its job. | The program goes on. |
| `failed` | The stage could not do its job. | Fix what `problem.reason` names, then run `problem.retry`, or skip the stage. |
| `skipped` | The program went past the stage: you skipped it, or a stub stood in for it. | The program goes on. |

A stage that starts again becomes `running`: its times reset, its problem and its skip fields go. Its earlier `outputs` and `evidence` are kept, and `earlierRuns` says how many of them there are. So a page never shows an earlier run's file or record as the running run's.

## The problem

Every stage that failed or waits carries a problem with four texts and its ways on:

| Key | What it holds |
|---|---|
| `title` | What happened, in a few words. |
| `reason` | Why, in the stage's own words. |
| `fix` | What you can do. |
| `retry` | The one line that goes on after the fix. |
| `ways` | The ways on, each one a button for the wizard's page. See [The ways on](#the-ways-on). |
| `parts` | Only on a card of Build and verify: the parts that wait on you, one row each. See [The parts that wait on you](#the-parts-that-wait-on-you). |
| `gateEntry` | Only when the problem is a gate entry that could not be started, or that failed before any change: the entry's label. |
| `detail` | Only when the problem keeps the machine's own words: an error as it was thrown, or where a setting is. It may name a file's path. The page shows it folded, under Details. The reason then says what happened in plain words, and names no path. |
| `needs` | What the problem asks you for, when a page has a block of its own for it. When the old application did not answer: `source-profile`: say how CodeLead starts it ([`codelead modernize source`](../cli/codelead-modernize-source.md)). Nothing is recorded, the record does not have your yes, it serves another address, or it cannot be read. `source-start`: CodeLead tried to start it from the record, and it did not come up. The record can be right: look at the application. The problem **Start the old application** has one of the two. **Record the journeys** has `source-profile` when nothing answered as the step opened and CodeLead may not start the application. On **Record the journeys**, and on **Initialize the rebuild** while it waits on the recordings, three more: `sign-in` (journeys would be left out, because a recording signs in another way), `recordings` (the rebuild would not read every recording) and `sign-in-not-compared` (a file could not be used to compare the sign-ins). |
| `steps` | What you do, in order, when it is a sequence. Each item is one thing to do. **Initialize the rebuild** has it while it waits on the recordings. A page draws the list from it. The items have no commands. `fix` says the same in one text, with the command of each. Absent when one of the `ways` is the whole answer. |
| `log` | Only with `source-start`, and only when CodeLead started the application: the file that holds the application's own output, from this folder, such as `.codelead/acceptance/servers/source.log`. A path outside the folder is not read. |
| `advice` | Only for a failure of the machine whose fix CodeLead's own words cannot name: the model's advice. See [The model's advice](#the-models-advice). |
| `by` | The build of the CodeLead that wrote the problem, as its `BUILD` stamp says it, for example `0.1.0+5285223a 2026-12-10T01:00:00.000Z`. Written whenever a stage ends with a problem and the build is known. Last in the problem. See [Which CodeLead wrote a problem](#which-codelead-wrote-a-problem). |

`retry` is always one of three forms, and the wizard runs it by itself: `codelead modernize next`, `codelead modernize continue`, or `codelead modernize run <stage>`.

The problem of the Observe stage, which waits for your recordings:

```json
{
  "title": "Record the journeys",
  "reason": "The Analyst's recordings are a person's: someone who knows the application walks its journeys while the Analyst records them.",
  "fix": "Record each journey with the Analyst view's \"Record a journey\", or run codelead analyst record --base http://localhost:5080/; then continue. When the application is not running, CodeLead starts it as the recorder opens and stops it as the recorder closes.",
  "retry": "codelead modernize continue",
  "ways": [
    {
      "command": "codelead modernize continue",
      "label": "The recordings are made: continue",
      "does": "Marks the recordings made, with those drafted so far, and runs the next stages; in approve mode each landing waits for your yes",
      "leaves": "The recordings drafted so far are the ones the later stages read",
      "safe": true
    }
  ]
}
```

This problem is written when the step opens, and again when `continue` does not go on. While no journey is recorded, the reason ends with `No journey is recorded yet. Continue asks before it goes on without any.` When a recording is not drafted, the reason then ends with the recordings and the time. For example: `When Continue last ran (2026-11-20 10:20 UTC): 2 recordings, 1 drafted. Not drafted, so the rebuild does not read it: analyst-recordings/2026-11-20T09-30-00Z.` The fix says how to draft it.

While this stage waits, `codelead modernize status` reads the folder again. With `--json`, the stage whose `id` is `recordings` in `stages` then has these keys as the folder is now, not as the file holds them:

| Key | What it says |
|---|---|
| `problem` | The same problem. The recordings follow `In the folder now:` in the reason. When every recording is drafted, no recording is named. |
| `summary` | The step's one line, with the same counts. It is there only when the file has it. |
| `recordings` | Plain counts: `{ "made": 3, "drafted": 1, "notDrafted": 1, "refused": 1, "empty": 0 }`. `made` is the number of recordings of a person. `drafted` is what the rebuild reads. `refused` have a draft that the walk's check refuses. `empty` is the number of recordings with no step: nothing was recorded, so they are not in `made`. An exploration is not counted. |
| `signIn` | How the drafted recordings sign in, beside the journeys that CodeLead has. See below. |

`status` does not write the file.

When `continue` marks the stage done, it writes `recordings` and `signIn` in the file, as they are at that moment. They are gone when the stage is opened again.

The rebuild's journeys are one file, and one file signs its users in one way. So a recording of another kind leaves journeys out. `signIn` says it before that happens:

```json
"signIn": {
  "known": true,
  "fits": "registered",
  "from": "model",
  "recordings": [{ "folder": "analyst-recordings/2026-11-20T09-30-00Z", "kind": "integrated" }],
  "leftOut": [{ "from": "model", "kind": "registered", "journeys": 20 }]
}
```

| Key | What it says |
|---|---|
| `known` | `false` until CodeLead has drafted its journeys from the code. Then `fits` and `from` are absent, and `leftOut` holds only recordings. |
| `fits` | The choice that fits CodeLead's journeys: `registered` (New users), `given` (Given accounts) or `integrated` (Integrated). `null` when no choice fits, as for an application with Windows authentication. |
| `from` | Whose journeys say so: `rebuild`, `model` (drafted from the code) or `explorer`. Absent, with `fits`, while there are none or they are not known. |
| `recordings` | Each drafted recording, the oldest first, with its kind. |
| `leftOut` | What the merge leaves out now, for the way it signs in. `from` is `recording`, `model` or `explorer`. `kind` can also be `windows`. A recording has its `folder`. |

`signIn` is absent when there is nothing to say, and when the sign-ins could not be compared. The problem's reason then names the file and why.

Two stages can have `signIn`:

- `recordings`: in `--json` while it waits, and in the file when `continue` marks it done. At that time `known` is often `false`: CodeLead drafts its journeys in a later stage.
- `rebuild-init`: while it waits on the recordings, before it makes the rebuild. `known` is then always `true`. The stage also has `recordings`, the plain counts. In `--json` both are as the folder is now, and so are `problem` and `summary`. When nothing is left out any more, the problem says so, and **Retry** makes the rebuild. When you made the rebuild yourself with `codelead rebuild init`, it says that, and **Retry** goes on. An answer is offered only while the folder is as it was when the stage stopped.

Beside `recordings`, the stage has `"rebuildMade": true` in `--json` once the rebuild is made. A recording that you make from then on must be [imported](../cli/codelead-rebuild-journeys.md). The file does not hold this key.

### Installed capabilities

`codelead modernize status --json` adds a top-level `codelead` object with `version`, optional `build`, and `features: ["answers-page", "run-go-on", "rebuild-progress", "run-limits", "stronger-model", "source-profile", "status-sign-in"]`. These describe the installed program, not the version that wrote the state file. A folder with no program gives the same object, beside `"started": false` and `words`, with exit code 1. A missing features list means none of these capabilities is advertised.

`status-sign-in` says that `codelead modernize status --json` takes [`--sign-in`](../cli/codelead-modernize-status.md#options).

`run-limits` says that the program writes Build and verify's [limits](#build-and-verifys-limits), and takes the answers `rebuildParts`, `rebuildHours` and `rebuildCost`. A page without it shows no limits panel.

`stronger-model` says that the view holds the [stronger model](#the-stronger-model-in-the-view), and that a question may have `form: "stronger-model"`. It also says that the progress holds `ladder`, `byRung` and `plan.stronger`, and that the program takes the answer `rebuildStronger`. A page without it shows no stronger model's field: the question's text form asks instead.

`source-profile` says that a page can ask how the old application starts and record the answer: `codelead modernize source` takes `--detect`, `--json` and `--use-address`, and a problem may have `needs`. A page without it shows no such block. See [What CodeLead can infer](../cli/codelead-modernize-source.md#what-codelead-can-infer).

A page that sees `answers-page` starts runs with `--answers page`. Otherwise it keeps using `--answers channel`. A page that sees `run-go-on` may append `--go-on` to the last command of a way with `goOn: true`: `then` when present, otherwise `command`. The earlier command of a two-command way never gets the flag. This includes a page-created **See what this stage needs now** way for a problem written by an earlier CodeLead. Keep **Run only this stage** without the flag. The unmodified command continues to work on older installations.

The waiting Build and verify card uses `command: "codelead modernize answer rebuildStart=yes"`, `then: "codelead modernize run rebuild"` and `goOn: true`. In approve mode the question is asked before every run of Build and verify, so that you see its limits each time. `answers.rebuildStart` is an optional, one-use `"yes"` accepted only while that card waits. The next run consumes it before starting, so pressing **Start Build and verify** does not ask the same question twice. A stale card cannot grant another run consent.

### The ways on

A person on the wizard's page needs nothing from outside the page. So each problem names its ways on as data, and each way runs one of the program's own commands. A file written by an older CodeLead has no `ways`: the page then shows `fix` and `retry`, as before.

| Key | What it holds |
|---|---|
| `command` | The program command it runs: `codelead modernize run <stage>`, `skip <stage> --reason`, `answer <key>=<value>`, `next`, `continue` or `mode approve\|unattended`. Never a chat command, never git. |
| `label` | The button's words, for example `Skip this stage`. |
| `does` | One line: what pressing it does. For a retry, what is different from the last run. |
| `leaves` | What it leaves behind. Every way that is not a plain run of a stage says what it leaves or what it loses. |
| `loses` | What you lose by it. |
| `safe` | `true` on exactly one way, and that way is first. It takes nothing back, loses no work and spends nothing by itself: a skip, an answer, or a run of a stage that calls no model. |
| `recommended` | `true` on the way that CodeLead recommends, when there is one. |
| `goOn` | Optional `true` when the way's last command runs a stage again. Keep both commands unchanged for older pages. A capable page appends `--go-on` to `then` if present, otherwise to `command`. It never appends it to the first command of a two-command way. After the final stage ends done, the next stages and their usual questions follow. |
| `needsReason` | `true` on a skip: the page asks for a sentence and passes it after `--reason`. |
| `reason` | With `needsReason`, optional: the sentence the page puts in the box first. The person may change it. A reopen of a part whose page lacks what another part's steps click carries one: what those steps click there. A page that does not read it asks for the sentence as before. |
| `needsValue` | `{ "words", "choices" }`: the page asks for a value (one of `choices` when given) and adds it to the command's last word. |
| `needsLimits` | `true` on **Go on with other limits…**: its command ends with the empty pairs `rebuildParts= rebuildHours= rebuildCost=`. The page shows its limits panel and fills each pair from it. |
| `more` | `true` on a way that is neither the safe one nor the recommended one, on a card of Build and verify. The page may fold it under the others. |
| `then` | A second program command, run when the first one succeeds. For example, an answer, then the stage again. |
| `confirm` | `{ "words", "accept" }`: the button stays off until you tick the box. `words` is a warning, such as no limit on cost; `accept` is the box's words. `loses` holds the warning too, for an older page. |

A retry is a way only when something can change from the last run. For example, a patch that the check refused because of a path that it never allows has no retry: only the skip. A problem that a model's reply caused can be composed again.

The problem of a gate entry that could not be started, after the patch was applied (shortened):

<!-- described, not captured -->
```json
{
  "title": "Transform S was applied; its gate entry 'security scan (findings absent)' could not be started",
  "gateEntry": "security scan (findings absent)",
  "ways": [
    { "command": "codelead modernize run in-place", "label": "Run the gate again", "does": "Runs only the gate on the tree as it is: no preflight, no patch, no model call. It passes only if what stopped the entry was fixed since", "leaves": "the patch stays applied", "safe": true },
    { "command": "codelead modernize answer gateSetAside=", "label": "Set aside with a reason", "does": "The change still lands, without this one check. Every other entry of the gate runs", "leaves": "The entry stays declared: the next landing runs it again. The record keeps the entry, why it could not start, and your reason", "loses": "The proof this entry gives for this landing", "recommended": true, "needsValue": { "words": "why the stage may go on without 'security scan (findings absent)' (kept on the evidence record)" }, "then": "codelead modernize run in-place" },
    { "command": "codelead modernize skip in-place --reason", "label": "Skip this stage", "does": "The stage is not run. Nothing of it changes the code", "leaves": "The patch already applied stays in the tree as it is, not validated and not committed (Run this stage now judges it by its gate alone); what the stage would have fixed after it stays as it is; the audit pack keeps your reason", "loses": "Everything this stage still had to do, until you run it again", "needsReason": true }
  ]
}
```

The problem of a stage that you stopped:

```json
{
  "title": "Pin the contracts: stopped",
  "reason": "stopped by the person",
  "fix": "Run the stage again when you are ready; what it finished before the stop is kept",
  "retry": "codelead modernize run pins"
}
```

### The model's advice

Sometimes a gate entry fails because of the machine, and CodeLead's own words cannot say how to fix it. Then the repair role's model gives steps a person can do, once. The problem keeps them in `advice`. CodeLead's own words stay in `reason` and `fix`. The advice is never one of the `ways`.

| Key | What it holds |
|---|---|
| `source` | Always `model`. |
| `model` | The model that wrote it, for example `qwen/qwen3.6-35b-a3b`. |
| `lines` | The steps, as lines of text: at most 8, each at most 300 characters. Secrets are taken out. |
| `at` | When the advice came. |

CodeLead never checks the advice, and never runs a command because of it. A page shows it with the label "Advice from the model (<model>). CodeLead did not check it". A file without `advice` reads as before. The switch is `failureAdvice` in the [configuration](configuration.md#failureadvice).

<!-- described, not captured -->
```json
{
  "title": "The gate entry 'security scan (findings absent)' could not be started",
  "reason": "Before any change, the gate entry 'security scan (findings absent)' could not be started on this machine: 'webapp' is not recognized as an internal or external command, operable program or batch file. This entry is CodeLead's own, and it could not start. You cannot fix this here. Set it aside with a reason, or skip this stage. Nothing was changed.",
  "gateEntry": "security scan (findings absent)",
  "advice": {
    "source": "model",
    "model": "qwen/qwen3.6-35b-a3b",
    "lines": [
      "1. The cause is CodeLead's own entry: cmd.exe read the | in its arguments as a pipe. You cannot fix this here.",
      "2. Choose Set aside with a reason; the rest of the gate still runs."
    ],
    "at": "2026-12-09T22:00:00.000Z"
  }
}
```

Other titles that you can meet: `<stage>: did not finish` (the process ended before the stage did), `An answer is needed`, `Answers are needed`, `The extraction gate needs your reasons`, `The extraction gate does not take CodeLead's reasons`, `<n> security findings are decisions for a person`, `Every security decision is made: the stage goes on at its next run`, `The rebuild still has CodeLead's default model settings`, `The model server of <roles> does not answer`, `The key of <provider> is not set`, `The rebuild's runs need your yes for a remote model`, `The rebuild waits for you` and `The rebuild is not finished`.

### Which CodeLead wrote a problem

A problem stays in the file until its stage runs again. After an update of CodeLead, the words of an earlier CodeLead can still be there. They can ask for something that the new CodeLead does by itself. So each problem keeps the build that wrote it, in `by`, last:

<!-- described, not captured -->
```json
"problem": {
  "title": "The extraction gate needs your reasons",
  "reason": "…",
  "fix": "…",
  "retry": "codelead modernize run model",
  "ways": [ "…" ],
  "by": "0.1.0+30300739 2026-12-09T09:00:00.000Z"
}
```

[`codelead modernize status`](../cli/codelead-modernize-status.md) compares it with the installed build. A problem without `by` was written before this field existed, so it counts as written by an earlier CodeLead. CodeLead runs no git command for this: it reads its own `BUILD` stamp. When the installed build is not known, nothing is compared. A file without `by` reads as before, and keeps its bytes.

## The coverage of the pins

The Pin stage writes `coverage` once it has measured the pins:

| Key | What it holds |
|---|---|
| `project` | The web project that the pins cover. |
| `counted` | `true` when the project has a narration, so that its facts are counted. |
| `memory`, `database` | For each pin level: `units` (`withTests` of `withFacts`), `facts` (`pinned` of `provable`) and `rules` (`pinned` of `provable`). |
| `walk` | The attribute facts, such as authorization attributes. No pin level proves them. The walk proves them. |
| `runtime` | The facts whose code needs the web runtime, such as a call of `FormsAuthentication.SignOut()`. The walk proves them too. Present when there is one. |
| `setAside` | The pins that CodeLead set aside, because the test process could not run them. `pin-levels.json` says which and why. Present when one was set aside. |
| `tests` | The tests of both characterization projects. |
| `units` | Without a narration: `withTests` of `all` units. |
| `pinsDatabase` | The database that the pins ran against, in words, or `null`. Never a password. |
| `increments` | The evidence ids of the landed pin increments. |
| `accepted` | When you went on with the pins as they stood (`pins=enough`). |

Example:

<!-- described, not captured -->
```json
"coverage": {
  "project": "webapp",
  "counted": true,
  "memory": { "units": { "withTests": 4, "withFacts": 4 }, "facts": { "pinned": 9, "provable": 9 }, "rules": { "pinned": 3, "provable": 3 } },
  "database": { "units": { "withTests": 4, "withFacts": 4 }, "facts": { "pinned": 10, "provable": 10 }, "rules": { "pinned": 4, "provable": 4 } },
  "walk": 8,
  "tests": 19,
  "pinsDatabase": "DefaultConnection: the file webapp.Characterization.Db/data/Store.mdf (attached to (LocalDb)\\MSSQLLocalDB)",
  "increments": ["ev-20261120094510-h3t6ma", "ev-20261120101204-q1w9ze", "ev-20261120102233-x7c2lp"]
}
```

See [Pins](../modernization/pins.md) and [Pin levels file](pin-levels-file.md).

## A stage's card details

Some findings of the security scan change who may do what when they are fixed. For example, `Delete accepts a write without [Authorize]`: the fix makes the visitor sign in. The Transform in place stage leaves each one to you. Its `details.security` holds them, so that the wizard's page shows them as rows:

| Key | What it holds |
|---|---|
| `decisions` | The ids of the findings that still wait for your decision: no waiver, and no decision of their own. |
| `findings` | A row for each such finding, waiting or decided, in the report's order. See below. |
| `waived` | How many findings of the report are waived, of any kind. |
| `elsewhere` | The findings that another transform or the rebuild closes: `class`, `findings` (ids), `closedBy`. You decide nothing for them. |
| `answer` | Your answer for all of them at once (`security=…`), once given. |

A row has the finding (`id`, `title`, `class`, `file`, `line`), and then:

| Key | What it holds |
|---|---|
| `decision` | The row's own decision: `waive`, `fix` or `open`. Absent while it waits. A finding that only your answer for all of them covers has no `decision`. |
| `reason` | A waiver's reason. |
| `words` | What the row says: `Waived: <reason>`, `Will be fixed at the next run`, `Left open`, `Fixed on purpose: landed (<record>)`. With an answer for all of them, a row without its own decision says so, for example `Left open (your answer for all of them)`. |
| `ways` | What you can do on the row, each with `command`, `label`, `does`, `leaves` and `loses`, as the ways of a problem. **Waive with a reason** (`codelead modernize waive <id> --reason`, with `needsReason`), **Fix this one on purpose** (`codelead modernize answer securityFix=<id>`), **Leave this one open** (`codelead modernize answer securityOpen=<id>`). The row's own decision is not offered again. A waived row and a row whose fix landed have none. |

Example: a card with four findings, after a waiver, a fix and an open. A real run wrote it. The ways of S-006 and S-007 are shortened here.

<!-- described, not captured -->
```json
"details": {
  "security": {
    "decisions": ["S-007"],
    "findings": [
      { "id": "S-004", "title": "Create accepts a write without [Authorize]", "class": "unauthorized-write-action", "file": "WebApplication1/Controllers/OrdersController.cs", "line": 30,
        "decision": "waive", "reason": "guests may place orders by design", "words": "Waived: guests may place orders by design", "ways": [] },
      { "id": "S-005", "title": "Edit accepts a write without [Authorize]", "class": "unauthorized-write-action", "file": "WebApplication1/Controllers/OrdersController.cs", "line": 40,
        "decision": "fix", "words": "Will be fixed at the next run",
        "ways": [
          { "command": "codelead modernize waive S-005 --reason", "label": "Waive with a reason", "does": "Records your reason for keeping S-005 as it is, with your name and the date: the stage never changes it, and the audit pack lists it as waived with your reason", "leaves": "the code as it is for S-005, and your reason on the record", "loses": "the protection the fix would add; a waiver is not taken back from this page", "needsReason": true },
          { "command": "codelead modernize answer securityOpen=S-005", "label": "Leave this one open", "does": "Records that S-005 stays as it is: the stage does not change it, and the audit pack lists it as open", "leaves": "the code as it is for S-005; you can choose again later", "loses": "the protection the fix would add: the exposure stays, on the record" }
        ] },
      { "id": "S-006", "title": "Delete accepts a write without [Authorize]", "class": "unauthorized-write-action", "file": "WebApplication1/Controllers/OrdersController.cs", "line": 50,
        "decision": "open", "words": "Left open", "ways": [ "… Waive with a reason, Fix this one on purpose …" ] },
      { "id": "S-007", "title": "Cancel accepts a write without [Authorize]", "class": "unauthorized-write-action", "file": "WebApplication1/Controllers/OrdersController.cs", "line": 60,
        "ways": [ "… Waive with a reason, Fix this one on purpose, Leave this one open …" ] }
    ],
    "waived": 1
  }
},
"securityDecisions": [
  { "key": "unauthorized-write-action:WebApplication1/Controllers/OrdersController.cs:Edit accepts a write without [Authorize]", "id": "S-005", "decision": "fix", "at": "2026-12-09T10:00:00.000Z" },
  { "key": "unauthorized-write-action:WebApplication1/Controllers/OrdersController.cs:Delete accepts a write without [Authorize]", "id": "S-006", "decision": "open", "at": "2026-12-09T10:00:00.000Z" }
]
```

`securityDecisions` is where your fixes and opens are kept. Each has the finding's key (`class:file:title`), its id when you decided, the decision and when. The key is kept because the ids are numbered again when the survey runs again. A waiver is not kept there: it is in `docs/codelead/security-waivers.json`. A waiver of a finding takes away its fix or open.

**When the card changes.** The stage's run writes `details` when it ends. A decision on a row (`waive`, `securityFix`, `securityOpen`) brings the rows up to date at once, and the problem too while the stage waits. The answer for all of them at once (`security=…`) changes the rows at the stage's next run, which its way runs right after it.

**What the stage does with the decisions.** A finding's own decision wins over the answer for all of them at once, for that finding. The stage fixes the findings marked fix. With `security=fix-all`, it also fixes the ones without a decision of their own. It names them by their ids, or by their class when the answer alone decides them all. It leaves the open ones. It never touches a waived one. It waits while a finding has neither its own decision nor an answer for all of them.

## A rebuild run's progress

While **Build and verify** runs, its stage has `progress`. The program writes it from the run's own summary. It writes it when a part starts, at each step inside the part, and when a part's session ends. The stage can still be `running` after the run ends. Read `progress.afterRun.words` to see why the run ended. Then read `progress.afterRun.phase` to see what the stage is doing now. `at` changes at every write.

| Key | What it holds |
|---|---|
| `at` | When it was written. |
| `run` | Which run the progress or the card is about: `startedAt`, `endedAt` once it ended, the `minutes` it worked, and `words`, such as `12-12 06:26Z to 20:24Z`. The stage's own `startedAt` and `finishedAt` are those of its last attempt. A later attempt that stops at its check keeps the last run's card, so the two can differ. Absent when an older CodeLead wrote it. |
| `afterRun` | Present only while the stage finishes work after the run ends. `words` gives the run's own reason for stopping. `phase` is `walk` (walking the journeys), `parity` (comparing with the old application), `report` (writing the report) or `plan` (reading the updated plan). During `walk`, `journey` appears when the walk reports its position. `journey.at` counts from 1 and `journey.of` gives the total. Other phases omit `journey`. While `afterRun` is present, `working` and `asks` are absent and `needsYou` is `false`. |
| `working` | The part in work: `part` (its id), `title`, `since`, and `step`: what the run does inside it now, and since when. See [The step inside a part](#the-step-inside-a-part). `titleWords` is the title as a person reads it, when it differs: a file's path in a title is said by the file's name, such as `the menu of the shell _Layout`. Absent between parts. |
| `parts` | `total`: the parts with work left when the run started. `taken`: the parts that the run has tried; the part in work counts once one of its sessions has ended, so it is never counted as tried and not accepted while its first session runs. `accepted`: of those taken, the parts accepted. `parked`: the parts left for a person. `parkedEarlier`: how many of them an earlier run left so, and this run did not work on. `setAside`: of those taken, the parts that only the run can settle. Each is absent when there are none. These are this run's counts. The whole plan's are in `plan`. |
| `parked` | Each part left for a person, with its `reason` and its `state` in one word (see [The states of a part](#the-states-of-a-part)). `from: "earlier-run"` marks a part that an earlier run left so. |
| `setAside` | Each part that the run set aside, and that only the run can settle: `part`, `reason`, and `next`: "Nothing is needed from you now: the run passed it by for the rest of this run, and the next run takes it again." `cause`, when the run names one, such as `no-progress` or `model-refused`. Never an ask. Absent when there are none. |
| `sessions`, `calls` | The sessions and the model calls so far. |
| `costUsd` | The cost so far, in dollars, when the calls are priced. |
| `byModel` | The calls and cost by model, the most calls first. Each has `label` (`local model`, `repair model`, …), `model`, `provider`, `where` (`local`, `remote` or `unknown`, as the configuration says), `calls`, `costUsd` (when the provider priced its calls), `costWords` and `roles`. `costWords` is `$1.07`, `no charge` for a local provider that reports no cost, or `cost not reported`. Each role has `role`, `roleNamed`, `calls` and `costUsd`. With `roleNamed: false`, the call named no role, and `role` is what it served, such as `preflight`. See [A model's cost](rebuild-run-summary.md#a-models-cost). |
| `asks` | Only what a person can settle: `words`, `part`, `state`, `forYou: true`, `kind`, and `ways` as the ways of a problem. A parked part, or one that landed and was not accepted, has **Reopen <part>**: `codelead modernize reopen <part> --reason`, with `needsReason`. See [`codelead modernize reopen`](../cli/codelead-modernize-reopen.md). An ask without `forYou` was written by an older CodeLead. See [The kinds of an ask](#the-kinds-of-an-ask). A parked part's ask also has `detail` (the gate's own last words), `record` (its last attempt's evidence record) and `advice` (two lines: is a reopen likely to help now, and is anything lost by waiting). Its `words` are one plain sentence by cause. See [A parked part's words](../modernization/rebuild.md#a-parked-parts-words). `from: "earlier-run"` marks an ask that an earlier run left, which this run carries. Such a part is an ask while the run goes on too, with its reopen: the run takes the reopen at its next part. |
| `report` | The run's live report, `run-report.html`, as the stage's outputs are written: relative to this folder, such as `../store-rebuild/.codelead/run-report.html`. |
| `summaryFile` | This run's own summary, `.codelead/rebuild-run-<stamp>.md`, once it is written. The run writes it when a part starts, at each step and when a part's session ends. Never an earlier run's. |
| `writtenWhen` | `each-step`: the run writes `progress`, its report and its summary when a part starts, at each step inside it, and when a part's session ends, and a sign of life in between. An older CodeLead wrote `part-start-and-end`: it wrote nothing while a part was in work, so "updated 13 minutes ago" was normal there. |
| `limits` | How far the run is from its limits. See [The limits on the card](#the-limits-on-the-card). Absent when an earlier CodeLead wrote it. |
| `plan` | The whole plan, first. See [The whole plan on the card](#the-whole-plan-on-the-card). Absent when an earlier CodeLead wrote it. |
| `window` | When runs went on by themselves after your go-ahead: `runs`, and `partsTaken` and `accepted` over all of them. Absent for a single run. |
| `alive` | `at` gives the time of the last sign of life and `every` the interval in seconds (30). Each progress write is a sign of life. The run also writes one every 30 seconds while working on a part. During `afterRun`, the stage continues to write one every 30 seconds, even within a single long journey. When `at` is much older than `every`, the run gives no sign of life. Absent when an older CodeLead wrote it. |
| `needsYou` | `false` when no ask for you is open: nothing is needed from you now. `true` when an ask in `asks` is for you. Absent when an older CodeLead wrote it. |
| `standstills` | Each time the machine stood still while the run went on: `from`, `to`, `minutes` and `words`. The time is not counted in any minutes of the run. See [When the machine stands still](rebuild-run-summary.md#when-the-machine-stands-still). Absent when it never did. |
| `stopping` | `true` after `codelead modernize stop`. If the run is still building a part, it finishes the model call in flight and checks what it made. During `afterRun`, Stop lets the final checks and report finish, then stops the program before any further stage starts. No further paid call starts. The stage stays `running` until that work finishes. |
| `ladder` | The run's stronger model in words: `on`, `words`, `model`, and `off.why` when it is off for this run because it does not answer. Absent when an older CodeLead wrote it. |
| `byRung` | The calls and cost of each model of the ladder: `rung`, `label` (`First model (with its repair rounds)`, `Stronger model`, `Intervention`), `calls`, `costUsd` when priced, `costWords` and `words`. The cost words are those of `byModel`: dollars when priced, `no charge` for a local model, `cost not reported` for another. A rung with no call says `not used`. Present when the ladder is on, or a model above the first was called. |

While a part is on the stronger model, `working.ladder` says so: `rung` (`repair` or `intervene`) and `words`. For example: `On the stronger model (remote-provider big-model): it parked on the first model.`

The whole plan's `plan.stronger` counts the parts that the stronger model takes over next. Its `words` say it first: `(2 for the stronger model, …)`. Those parts are in no other group, so the groups add up to the parts left.

### The step inside a part

`progress.working.step` says what the run does inside the part in work. The run writes it at each change of step. A change inside a step, such as the walk's next journey, is written at most every few seconds.

| `kind` | `words` |
|---|---|
| `preflight` | `Reading the part and its files` |
| `composing` | `Writing the change`, with the model when it is known, and the repair round on a repair: `Writing the change (repair model …, repair round 2 of 8)` |
| `checking` | `Checking the change` |
| `validating` | `Building and testing`, with the gate's entry it runs: `Building and testing: dotnet test` |
| `committing` | `Saving the change as a commit` |
| `walking` | `Walking the application`, with `: journey 3 of 12` when the walk says which |
| `judging` | `Judging the walk` |

Each step also has `since`, when it began. It may have `role` and `model`, `round` (`at`, `of`), `entry` (the gate's entry), and `journey` (`at`, `of`). A detail that is not known is left out.

### The whole plan on the card

`progress.plan` says how the whole plan stands, so a second run never reads as a start from zero. It is read from the plan's own states, so it counts what every run accepted. This run's own count comes second, and is said as this run's.

| Key | What it holds |
|---|---|
| `total` | The parts to build: every part the plan does not drop. |
| `accepted` | The parts accepted and finished, by every run so far. An accepted part that is not finished yet is not in this count: it is in `left`. |
| `unfinishedBefore` | The parts an earlier run accepted that are not finished yet. It has the same keys as `thisRun.unfinished`. Absent when there are none. |
| `rechecking` | `total` counts earlier acceptances, split into `checked` and `pending` across all reasons. When reasons include more than changed walk rules, `walkRules` gives the count for those rules alone. `otherPending` counts checks without an earlier acceptance separately. The field disappears when no checks remain. |
| `thisRun` | This run's own count: `accepted`, `taken`, `leftAtStart` (the parts left when it started) and `words`, such as `This run: 0 of 60 parts left accepted · 1 taken`. `unfinished` is there when some of those parts are not finished yet. Its `parts` says how many. Its other keys say what they wait for: `dependency` (another part), `person` (you), `later` (you, after the run), `parked`, `stronger` (the stronger model), `blocked` (the plan's blockers) or `left` (a run can take it now). |
| `left` | The parts not finished. |
| `ready` | Of those left, the parts a run can take now. |
| `parked` | Of those left, the parked parts. |
| `waitingOnPerson` | Of those left, the other parts that wait on you. |
| `waitingAfterRun` | While a run goes on: of those, the parts no button acts on now (no walk could judge it, it reads no data, its journey needs a correction, or it waits on you to reopen another part whose page lacks what its steps click). They wait for you after this run. Absent when there are none. |
| `waitingOnParts` | Of those left, the parts that wait on a part that is not built yet. |
| `blocked` | Of those left, the parts that the plan's blockers hold. Absent when there are none. |
| `setAside` | The parts this run set aside. Absent when there are none. |
| `forRun` | The parts left that a run can take at all: none parked, none asked about. |
| `runs` | Every run so far, this one too: `count`, `minutes`, `costUsd` (the paid calls, when a model is paid), `atLeast: true` when a run could not say all it paid, `thisRun` (`minutes`, `costUsd`) and `words`, such as `All runs: 3, 9 h 12 min, $3.41 · this run: 14 min, $0.06`. |
| `pace`, `estimate` | The pace and the estimate, when the pace is known. |
| `words` | The whole plan's line: `9 of 69 parts accepted and finished · this run: 0 so far · 60 left (1 parked, 38 wait on a part)`. |
| `estimateWords` | The parts left and the estimate: `57 parts left, about 24 hours at this pace`. |

The time and cost of every run come from the runs' summaries. An older summary counts too: its calls by model, else its cost.

When the stage ends, `details.rebuild.plan` keeps the last one.

### The limits on the card

`progress.limits` says how far the run is from each limit. The time and the paid calls count from your go-ahead, over every run that went on by itself after it. The parts count this run's own.

| Key | What it holds |
|---|---|
| `since`, `runs` | When the go-ahead was, and how many runs went since. |
| `parts` | `taken` and `limit`, a number or `all`. |
| `minutes` | `gone` and `limit`, a number or `none`. `gone` counts the minutes worked. `stoodStill` is the time the machine stood still, which is not counted. It is absent when the machine never stood still. |
| `cost` | `paidUsd`, `limit` (a number or `none`), `warnAt` (80 percent of the limit), `near: true` once the paid calls reach it, and `notReported` (`calls`, `models`) for paid calls that report no cost. `stronger` (`usd`, `words`): of the paid calls, the stronger model's, while the ladder is on. Absent when every model is local. |
| `fixed` | The limits that the run's command line fixed. A change on the page does not apply to them. |
| `changed` | The last change the run took: `at` and `words`. |
| `waiting` | While the run waits for a model server: `since` and `until` (ISO times), `words` (the server by its role and its provider, with no time and no address), and `detail` (its address). |
| `words` | The line the card shows: `11 of 12 parts of this run · 4 h 37 min of 8 h · $1.18 of $20`. |

At 80 percent of the cost limit, `asks` holds an ask of kind `cost-near`, with no part:

<!-- described, not captured -->
```output
The paid calls reached $16.20 of the $20 limit. The run stops before its next part once they reach $20.
```

Its ways are **Raise the limit** and **Stop the run**. **Raise the limit** runs `codelead modernize answer rebuildCost=`, with `needsValue`. The time limit has the same ask, of kind `time-near`, with `rebuildHours=`.

### The states of a part

Each part that the run took has one state, said with one plain word. The run's lines, its summary (`word`), its report and `progress` use the same word.

| Word | What it means | Waits on you? |
|---|---|---|
| `accepted` | A walk accepted it. | No. |
| `present` | Nothing was to change, and the walk of the tree as it stands passes its own steps. | No. |
| `landed` | It landed, and no walk judged it yet. The run judges it again by itself once a walk can reach it. | No. |
| `waiting` | It is accepted on what regresses. Its own steps wait on a page that another part builds. | No. |
| `parked` | The run stopped trying it. You reopen it. | Yes: **Reopen**. |
| `not accepted` | It landed, and its walk did not accept it after its repair rounds. You reopen it. | Yes: **Reopen**. |
| `set aside` | The run passed it by for the rest of this run. The next run takes it again. | Only when only you can unblock it, or when the run before set it aside for the same cause. Then it is an ask, with its ways. |
| `not settled` | The run stopped before it was settled. | No. |

### The kinds of an ask

| `kind` | When | Its other keys | Its ways |
|---|---|---|---|
| `parked`, `not-accepted`, `repairs-left`, `ladder-ask`, `set-aside` | One part waits on you. | | **Reopen <part>** |
| `changes` | The rebuild folder holds changes CodeLead has no record of making, and parts wait on them. One ask a run, for every part. | `parts`, `files` | **Leave them as they are** (recommended), **Commit them as they are** (`codelead modernize answer rebuildChanges=leave` or `=commit`), **Stop the run** |
| `commit-failed` | CodeLead could not save what an earlier landing left uncommitted as a commit. The words say what to fix and where, then quote git's own words, such as a pre-commit hook's. | `parts`, `files` | **Let the run go on** (recommended, `codelead modernize answer rebuildGoOn=commit-failed`), **Stop the run** |
| `commits-off` | The run is set not to save its work as commits: the run profile or the machine sets `CODELEAD_CHECKPOINT_COMMITS` to another value than `1`. The words say where the setting is. | `parts`, `files` | **Let the run go on** (recommended, `codelead modernize answer rebuildGoOn=commits-off`), **Stop the run** |
| `again` | The run before set the same part aside for the same cause. | `runs`: in how many runs in a row | **Reopen <part>**, **Stop the run** |
| `reopen-page` | The part's own steps pass through another part's page, which stood and lacked what they click. Reopening this part does not help. | `detail` | **Reopen <the other part>**, with `reason` filled with what the steps click there |
| `failing-tests` | Tests of earlier landings fail on the code as it stands. One ask a run, for every such test. The words name the tests and the command that shows each failure. | `parts`, when more than one part owns them | None: correct the code or the test, then start the run again |

Each way carries what it does, what it leaves and what you lose. An answer given while the run goes on is taken at its next part. The stage may read `running` with no run alive behind it. Then the answer is kept for the next run, which takes it before its first part. The words say so.

The ways' own words:

| Way | Does | Leaves | Loses |
|---|---|---|---|
| **Leave them as they are** | The run goes on over them: it builds the parts that do not need a check again; the parts that wait on them are set aside for the rest of this run | These changes as they are, uncommitted | The waiting parts are not checked again in this run; the next run asks again while the changes are there. If a part later changes one of these files, these changes go into that part's commit; the run names the file when it does. |
| **Commit them as they are** | Commits exactly the files the ask showed, as they are, in one commit that says CodeLead has no record of making them; the run takes the answer at its next part and checks the waiting parts again. A change that is not in this list is not committed | Every other file as it is | Nothing: the files stay as they are; the commit only records them |
| **Let the run go on** | Nothing changes: the run goes on, and these parts wait for the next run | Everything as it is | These parts are not checked again in this run |

Example: the first part's session has ended, and one part is parked. A test's run wrote it; the way's words are shortened here.

<!-- described, not captured -->
```json
"progress": {
  "at": "2026-12-10T19:42:00.000Z",
  "parts": { "total": 43, "taken": 4, "accepted": 1, "parked": 1, "setAside": 1 },
  "parked": [{ "part": "shell:menu", "reason": "CodeLead could not read the model's answer for this part, twice in a row.", "state": "parked" }],
  "setAside": [{ "part": "identity-seam", "reason": "The rebuild folder holds changes CodeLead has no record of making (notes.txt). … You chose to leave those changes as they are.", "next": "Nothing is needed from you now: the run passed it by for the rest of this run, and the next run takes it again." }],
  "sessions": 5,
  "calls": 15,
  "costUsd": 0.2311,
  "asks": [
    { "words": "shell:menu: CodeLead could not read the model's answer for this part, twice in a row.", "part": "shell:menu", "state": "parked", "forYou": true, "kind": "parked",
      "detail": "the patch check refused the same change twice: CodeLead file marker <<<FILE path=\"web/src/App.tsx\" … cannot be read: …",
      "record": "ev-20261210194100-x2k9qa",
      "advice": [
        "Trying again now will likely end the same way: the same model wrote an answer CodeLead could not read, twice. What would change that: a newer CodeLead, another model on the repair row, or a change to the plan.",
        "Nothing is lost by waiting: the part stays as it is. 3 parts that need it wait with it."
      ],
      "ways": [{ "command": "codelead modernize reopen shell:menu --reason", "label": "Reopen shell:menu", "does": "Plans shell:menu again with your reason …", "leaves": "…", "loses": "…", "needsReason": true }] }
  ],
  "report": "../store-rebuild/.codelead/run-report.html",
  "summaryFile": "../store-rebuild/.codelead/rebuild-run-20261210T184535Z.md",
  "writtenWhen": "part-start-and-end"
}
```

When the stage ends, the program removes `progress`, including `progress.afterRun`. The stage keeps the run's summary in `details.rebuild`, including the parts, any asks, the cost and the report. It omits `afterRun`, `working`, `writtenWhen`, `alive`, `needsYou` and `stopping`. If an error prevents the stage from finishing after the run, `details.afterRun` can record the failed `step` and its `words` separately.

### The parts that wait on you

When Build and verify waits and the plan is not finished, its card has the same shape every time:

- **`reason` starts with where it stands,** in one line: `9 of 69 parts built and accepted. The run stopped at its limit of 12 parts.` Then at most one sentence says why something waits on you: `38 parts wait on one part that is parked: the shell's menu.`
- **`parts` holds a row for each part that waits on you,** in the order to take them.
- **One way is recommended:** the one that moves the plan the most. It is usually **Reopen <part>, then build what is ready**, for the part most others wait on. Its first sentence says how many: `38 parts wait on it.`
- **A reopen that will likely end the same way is never recommended.** The reason then says why, and what would change that.
- **When no way can help,** none is recommended, and the reason says why.

A row's keys:

| Key | What it holds |
|---|---|
| `part`, `title` | The part's id and its title. |
| `state` | Its state in one word: `parked`, `not accepted`, `landed` or `waiting`. |
| `words` | Why it waits, in one plain sentence. No id, step or file. |
| `detail`, `record` | The machine's own words and the evidence record, for a fold on the page. |
| `waiting` | How many parts of the plan wait on it, directly and through others. |
| `order` | Its place in the order, 1 first. |
| `after` | The part it needs that waits on you too, with the words `Do this after <title>: it needs it.` |
| `advice` | For a parked part: is a reopen likely to help now, and is anything lost by waiting. |
| `from` | `earlier-run` when an earlier run left it so, and the run that just ended did not work on it. |
| `kind` | Which list it belongs to: `waits-on-you` (the parts that wait on you) or `not-built` (the parts this run could not build, which wait on nobody). The page titles the two lists apart. |

A row's title is the plan's own. Every label and sentence says it as a person reads it: a file's path by its file's name (`the menu of the shell _Layout`), a route as it is. Two titles that would read the same keep the parent folder where they differ (`Admin/_Layout`), else the part's id in brackets.

## Build and verify's limits

The rebuild stage has `limits`, last on the stage: Build and verify's limits as the page shows them. The program writes it at these moments:

- at its start, and after Initialize the rebuild;
- on a limits answer;
- before the question that starts a run;
- while a run goes on, and when the stage ends.

It stays across the stage's runs. A file without it keeps its bytes.

| Key | What it holds |
|---|---|
| `at` | When it was written. |
| `from` | `rebuild`: the rebuild's settings. `answers`: the answers kept until the rebuild exists. |
| `parts` | `value` (a number or `all`), `set` (said on purpose), `recommended` (`all`), `max`, `words`, `why`. |
| `hours` | `value` (hours or `none`), `minutes`, `set`, `recommended`, `max`, `min`, `words`, `why`. |
| `cost` | `value` (dollars or `none`), `set`, `recommended`, `max`, `min`, `words`, `why`, `paidModels`, and `notReported` when a paid model reported no cost in the last run. `stronger`: of the paid calls of the run going on (else the last run), the stronger model's, with `usd` and `words`, such as `of which the stronger model: $2.28`. `paidUsd` beside it is all that run's paid calls: the whole the share is of. Absent when every model is local. |
| `local` | An empty `cost.paidModels` can also mean setup is incomplete. Only `local` with `from: "rebuild"` confirms that every model is local. Earlier versions could set `local` while setup was incomplete. The message reads `Every model of this rebuild is local: its calls cost nothing, and no cost limit is needed.` |
| `untilFinished` | `true` when there is no limit on parts and none on time. |
| `compose` | `words`: the compose model and whether its calls are paid. |
| `pace` | `known: true` with `parts`, `minutesPerPart`, `paidUsdPerPart`, `models` and `words`. Below 3 matching parts: `known: false`, with `words: "not enough parts on this model yet to estimate"`. The newest matching runs supply at least 20 parts when available. Whole runs count, so the sample can exceed 20. The words name the sample and models. |
| `plan` | `left`, `forRun`, `estimate` (`minutes`, `paidUsd`) when the pace is known, and `words`. |
| `implications` | For each limit and each direction (`raise`, `lower`, and `all` or `none`): `does`, `leaves`, `loses`. |
| `warnings` | `untilFinished` and `noCostLimit`, each with `words` and the box's words, `accept`. `notReported` when a paid model reported no cost. |
| `other` | The numbers the run uses that the page names and does not change: `repairs`, `parking`, `notBuiltInARow`, `waitForModels`, each with `value` and `words`. Once a stronger model is chosen, `ladder` too: "A part the first model cannot finish gets 2 tries on the stronger model, then one intervention of at most $5." |
| `stronger` | The stronger model, shown and changed with the limits. See [The stronger model in the view](#the-stronger-model-in-the-view). Absent when an earlier CodeLead wrote the view. |

### The stronger model in the view

`limits.stronger` holds the model that takes over a part that the first model cannot finish. See [The stronger model](../extension/modernize-wizard.md#the-stronger-model).

| Key | What it holds |
|---|---|
| `choice` | `source` (the old application's repair model), `model` (another model you chose), `none`, `not-chosen`, or `env` (an environment variable sets it for every run). |
| `model` | The model in force: `provider`, `model`, `where` (`local`, `remote` or `unknown`) and `words`. |
| `from` | Where it comes from, in words, such as `the old application's repair model`. |
| `source` | The old application's repair model, when it has one: `provider`, `model`, `where`, `address`, `words`, and `repairRoleAlready` (the rebuild already calls it for its repair rounds). `same: true` when it has the first model's name, on any provider. |
| `recommended`, `why` | `source` when the old application has a repair model that is not the first model itself, else `null`. |
| `words` | One line, such as `Stronger model: remote-provider big-model (the old application's repair model)`. |
| `priceWarnings` | Warnings for active models with no price or roles that cannot be resolved. Each warning names the affected roles or rungs. An empty list means the check found none. Older views can omit this field. |
| `unresolved` | True when a role or rung cannot be resolved. The warning identifies the problem. Only resolved paid models appear in `cost.paidModels`. |
| `source.priceRisk`, `intervention.priceRisk` | `unpriced` when no price is available, or `reported` when the provider must supply the cost. Absent for local or priced models and in older views. An unpriced intervention has time and turn limits only. |
| `candidates[].pricing` | The provider's `kind` is `local`, `reported` or `table`. For a table, `models` holds base names and `decisions` gives the `id` and `priced` flag for each listed model. Check a typed id with [models --pricing --model](../cli/codelead-models.md). |
| `tries`, `intervention` | The tries a part gets on it (2), and the intervention after them: `maxCostUsd`, `maxTurns`, `maxMinutes` and `words`. |
| `paid` | `true` when the model is a remote one. |
| `implications` | For `source`, `model` and `none`: `does`, `leaves`, `loses`. An answer of the limits alone says them again with the new cost limit, and leaves the rest as it was. |
| `candidates` | The providers another model may be chosen from: `provider`, `where`, `address`, `key` (`variable` and `set`, never a value, or `null` when it needs none), `models` when the provider was asked for its list, and `words`. |
| `problem` | When the stronger model does not answer, or its key is not set: `words`, and `settings` (`provider` and `variable`) for the link to the Settings page. |
| `fixed` | Why a change here does not apply: a variable of this machine sets it. |
| `counts` | `from the next part`. |

Before any part is built, the pace says "not known yet (no part was built so far)".
After parts are built, an insufficient matching sample says "not enough parts on this model yet to estimate (2 of the 3 needed)".
The start question omits the compose line when its model is unnamed. A named model includes whether its calls are paid.

The pace uses matching compose, stronger and intervention models. Unidentified runs and runs that changed models are excluded.

The recommended values come from the plan and the pace:

- **Parts:** always `all`. The time and the cost limits are the guards.
- **Hours:** the estimate and half again, from 1 to 168. While the pace is unknown, `recommended` is `null`.
- **Cost:** the estimate and half again. Add the intervention allowance for each part in the whole plan’s `stronger` group when intervention costs can be counted. Parts waiting on the person add nothing. Without a ladder or with no parts in that group, there is no allowance. Round up to the next $5, at least $5. While the pace is unknown, `recommended` is `null`.

An unknown pace leaves your entered limits intact. New rebuilds still start with the defaults of 8 hours and $20.

When a limit stops a run, the stage waits with a card that names the limit. See [Build and verify's limits](../extension/modernize-wizard.md#build-and-verifys-limits). The card has the shape of [The parts that wait on you](#the-parts-that-wait-on-you). Its ways:

1. **Stop building: go on with what is built**, the safe one.
2. The recommended way. After a parts or a time limit, it is a reopen that moves the plan the most, else **Go on with the same limits**. After a cost limit, it is **Go on with other limits…**.
3. The others, with `more`: **Go on with the same limits**, **Go on with other limits…** (with `needsLimits`), the reopens, the skip.

## Answers

[`codelead modernize answer`](../cli/codelead-modernize-answer.md) records answers as `key=value` pairs. Nothing runs. There are three kinds:

- **Stored answers** are kept in `answers`. You can give one at any time, whatever stage waits. A stage reads it when it runs.
- **Acts** act on a stage, and are never kept. You can give one only while its stage waits or failed.
- **Decisions on one finding** (`securityFix`, `securityOpen`) are kept on the Transform in place stage, in `securityDecisions`. You can give one at any time except while that stage runs. See [A stage's card details](#a-stages-card-details).

| Key | Kind | Values | What it decides |
|---|---|---|---|
| `rebuildFolder` | stored, always written | a folder beside the old application | Where the rebuild is made. The default is `../<folder name>-rebuild`. |
| `template` | stored, always written | a template's name or folder | The rebuild's template. The default is `dotnet-next-shadcn`. |
| `framework` | stored, always written | `net10.0` or `net8.0` | The new API's framework, and the target of the in-place upgrade. |
| `identity` | stored, always written | `keep` or `drop` | Whether the rebuild keeps the old accounts. |
| `database` | stored, always written | a connection string's name, or `sample-seed` | What the new API reads. |
| `pinsDatabase` | stored, once given | `done`, `env:<NAME>`, or the path of a copy of the database file | Where the database pins' own database is. `done` means that you wrote the connection in the pins' git-ignored connections file. Never a connection string. |
| `security` | stored, once given | `fix-none`, `fix-all` or `decided` | What the In place stage does with the security findings whose fix changes who may do what, for those without a decision of their own. `decided` means that you waived or fixed each one yourself. |
| `securityFix` | decision on one finding | a finding's id, such as `S-004` | The stage's next run fixes that finding on purpose. It wins over `security` for that finding. |
| `securityOpen` | decision on one finding | a finding's id | The stage leaves that finding as it is, and the audit pack lists it as open. It wins over `security` for that finding. |
| `rebuildModels` | `source` is an act; `keep` is stored, once given | `source` or `keep` | `source`: the rebuild's `.codelead/config.json` gets the old application's model settings now, and the keys' variables go into the rebuild's git-ignored `.env`. It is never kept. `keep`: the rebuild keeps its own model settings, and the check before its stages does not ask again. See [The check before the rebuild's stages](../extension/modernize-wizard.md#the-check-before-the-rebuilds-stages). |
| `sampleSeed` | stored, once given | `make`, `copy` or `mine` | With `database=sample-seed` and an old application that keeps no SQL script: `make` uses the scripts that CodeLead writes from the schema read from the code (made-up rows); `copy` uses CodeLead's schema and the rows of the pins' SQLite copy of the old database (git-ignored, never committed); `mine` means that you put the scripts in the API project's `SampleSeed` folder yourself. See [The sample database's scripts](../extension/modernize-wizard.md#the-sample-databases-scripts). |
| `blockedParts` | stored, once given | `go-on` | Parts of the rebuild wait on what only a person can give: the rebuild builds the parts that do not wait on it. See [The rebuild's own ground](../extension/modernize-wizard.md#the-rebuilds-own-ground). |
| `rebuildStronger` | setting | `source`, `none` or `<provider>:<model>` | Build and verify's stronger model. Before the rebuild exists, it is kept here, and Initialize the rebuild writes it. After that, it goes into the rebuild's settings and is not kept, except `none`: kept so that CodeLead does not ask again. See [The stronger model](../extension/modernize-wizard.md#the-stronger-model). |
| `rebuildApproveUnattended` | setting | `on` or `off` | Whether a run that nobody attends approves the rebuild's dependency list by itself. Before the rebuild exists, it is kept here, and Initialize the rebuild writes it. After that, it goes into the rebuild's manifest (`run.dependencies.approveUnattended`) and is not kept. |
| `rebuildDependencies` | stored, taken once | `approve:<hash>` | A person's approval of the dependency list that Build and verify's card showed, named by its hash. The next start of Build and verify takes it, and removes it. A list that changed since is asked again. See [The rebuild's own ground](../extension/modernize-wizard.md#the-rebuilds-own-ground). |
| `undraftedRecordings` | stored; `leave-out` until the rebuild is made | `draft` or `leave-out` | What the program does with the recordings that the rebuild does not read, at the Recordings step and when it makes the rebuild: draft them, or go on without them. `continue` also writes `leave-out` when you choose it. Kept with a short code of those recordings, for example `draft:3f0c9a1b2d4e`: the answer is not used for other recordings. See [A recording that is not drafted](../cli/codelead-modernize-continue.md#a-recording-that-is-not-drafted). |
| `noRecordings` | stored, taken once | `go-on` | The next `codelead modernize continue` goes on though no journey was recorded by a person. It is not used when a journey was recorded since. See [No recording at all](../cli/codelead-modernize-continue.md#no-recording-at-all). |
| `mixedSignIn` | stored until the rebuild is made | `go-on` | The program goes on though journeys are left out for the way they sign in, at the Recordings step and when it makes the rebuild. `continue` also writes it when you choose to go on. Kept with a short code of what is left out: the answer is not used when that changed. See [A recording that signs in another way](../cli/codelead-modernize-continue.md#a-recording-that-signs-in-another-way). |
| `pins` | act | `enough` | Marks the Pin stage done as it stands, and you go on. |
| `rebuild` | act | `enough` | Marks the Rebuild stage done with what is built, and you go on to the audit pack. |
| `rebuildChanges` | act | `commit` or `leave` | The answer to the rebuild run's ask of kind `changes`. It is written for the run, which takes it at its next part (or for the next run, before its first part). The answer keeps the files that the ask showed: `commit` commits only those. The ask leaves the card at once. |
| `rebuildGoOn` | act | `commit-failed` or `commits-off` | **Let the run go on**, for the rebuild run's ask of that kind. Nothing changes; the ask is not raised again in that run, and its parts are set aside with the reason. Taken as `rebuildChanges` is. |
| `gateSetAside` | act | a reason | Sets aside, for the next run of a stage, the gate entry that the stage's problem names (`gateEntry`). The stage's gate runs without it, and the landing's evidence record keeps your reason. Taken only while a stage waits or failed on such an entry. |

An answer that the program always writes is `null` until you give it. An optional one appears only once given.

```console
codelead modernize answer security=fix-none
```

```output
Answers recorded: security=fix-none.
```

A value that the program does not take is refused, and nothing is recorded. The exit code is 2:

```output
Refused: security=maybe: fix-none (the findings that change who may do what stay open), fix-all (the in-place stage fixes them too) or decided (you waived or fixed each yourself). Nothing was recorded.
```

The answers `framework`, `identity` and `database` reach the rebuild's manifest. See [Rebuild manifest](rebuild-manifest.md).

## A skipped stage

[`codelead modernize skip`](../cli/codelead-modernize-skip.md) `<stage> --reason <WHY>` goes past a stage that failed or waits. In the chat, it is `/modernize --skip <stage> --reason <why>`. The stage then has:

| Key | Value |
|---|---|
| `status` | `skipped` |
| `finishedAt` | the time of the skip |
| `problem` | `null`: a skipped stage has no problem. |
| `skippedBy` | `"person"` |
| `skipReason` | your reason |
| `skippedAt` | the time of the skip |
| `ways` | one way on: **Run this stage now** (`codelead modernize run <stage>`), the safe way |
| `evidence` | the stage's earlier records, and the skip's own record |

The skip writes a `modernize` evidence record with `status: "skipped"`, your reason, the status that the stage had and its problem. See [Evidence record format](evidence-record-format.md#the-fields-of-a-repository-read-and-of-the-program). The [audit pack](../modernization/audit-pack.md) states every skipped stage first in its README: who, when and why.

A stage that the program skipped itself, such as a stage that `CODELEAD_MODERNIZE_STUB` names, has none of the three skip fields.

The skip is refused, and nothing is recorded, when:

| The stage | The words |
|---|---|
| is `recordings` | `Refused: Record the journeys is not skipped: say the recordings are made (or that none will be): codelead modernize continue. Nothing was recorded.` |
| is `pending` | `Refused: Transform in place has not run (it is pending): a stage is skipped only when it failed or waits for you; run it first (codelead modernize run in-place). Nothing was recorded.` |
| is `running` | `… is running: wait for it to end, or stop it (codelead modernize stop); a stage that failed or waits can be skipped` |
| is `done` | `… is done: nothing to skip` |
| is skipped already | `Refused: Pin the contracts is skipped already (by the person: The pins wait for a copy of the database; the team goes on with the transforms first.): codelead modernize next goes on. Nothing was recorded.` |
| has an empty reason | `Refused: skipping <title> needs a reason: --reason <why> …` |

Without the `--reason` option at all, the command line itself is refused, with exit code 2: `error: required option '--reason <text...>' not specified`.

## How CodeLead reads the file

- **A stage that the file lacks** reads as `pending`. A file of an older program keeps working.
- **A `current` that is not a stage id** is computed again from the statuses.
- **A `mode` that is not `unattended`** reads as `approve`.
- **The file is refused** when it is not JSON, or when its `schema` is not `codelead.modernization/1`. It is refused too when a stage has a status that is not one of the six. Every program command then ends with exit code 2:

```output
Refused: .codelead/modernization.json: the stage pins has the status "paused", not one of pending, running, waiting, done, failed, skipped.
```

The wizard says: "The modernization state could not be read. Check .codelead/modernization.json, then refresh this page." Fix the file, or remove it to start the program again with `codelead modernize start`. The stages' evidence records stay in `.codelead/evidence/`.

### A file that a stop damaged

A restart, a power loss or a killed process can stop CodeLead while it writes. On Windows, a power loss can leave the file full of zero bytes, or cut short. CodeLead does not refuse such a file. It rebuilds it:

1. It reads the last good copy, `.codelead/modernization.json.last-good`.
2. It checks the copy against the program's evidence records. A stage that ended after the copy was written ends as its record says.
3. It says so once, in a note. For example:

```output
Note: .codelead/modernization.json could not be read (1820 bytes, every one zero: a stop before the system kept its bytes); it is rebuilt from its last good copy of 2026-12-05 14:31Z, checked against the program's evidence records (no stage ended after it).
```

`status` only reads the copy. The next run, or any command that changes the program, writes the file back. `status --json` adds a `rebuilt` object at the end: `from`, `copyAt`, `damage`, `added` (the stage ends taken from the records) and `words`.

A stage whose process ended after its evidence record was written, but before the state file was, ends as its record says. The next run notes it: `Note: Extract the model ended done before its process did (its evidence record ev-…); the state file says so now.`

When the copy cannot be read either, CodeLead says why, and the one way on:

```output
Refused: .codelead/modernization.json cannot be read (1820 bytes, every one zero: a stop before the system kept its bytes), and there is no last good copy beside it, so it cannot be rebuilt.
  The way out: remove .codelead/modernization.json and run codelead modernize start again: what the stages made stays in the folder, and the transforms and pins whose evidence records say they landed are not run again.
```

The same care goes to the other files that a run writes as it works. These are each evidence record, the gate file `.codelead/validation.json`, the run lock, the open question, and the session's own files. Each is written to a temporary file first, flushed to the disk, then renamed. The gate file keeps its own last good copy, `.codelead/validation.json.last-good`.

## The open question

A stage can stop and wait for a person in the middle of its run. For example, Transform in place asks `Apply this patch? [Y/n]` before each landing. While the run waits, CodeLead writes the question to `.codelead/question.json`. Another process can read it there and answer it.

| Fact | Value |
|---|---|
| Path | `.codelead/question.json` in the old application's folder. |
| Schema | `codelead.question/1`. |
| Written by | A run of `codelead modernize start`, `next`, `run` or `continue`, while one of its questions waits. One question at a time. |
| Removed | When the question is answered, when the run is stopped, and when the run's process ends. The next run removes a question that a run left behind. |
| Read by | [`codelead modernize status`](../cli/codelead-modernize-status.md), [`codelead modernize answer --question`](../cli/codelead-modernize-answer.md#answer-a-question-that-a-run-asks), and any other process that answers it. |
| In git | No, ignored. CodeLead adds it to `.codelead/.gitignore` before it writes it. |

The question is written when the run can be answered from outside:

- the run reads a terminal, so a person can type the answer there; or
- the run was started with `--answers channel` or `--answers page`, for example by a page that answers its questions.

A run with no terminal and without either channel mode writes no question. It declines its questions, as before.

With `--answers page`, the question always has `terminal: false`; no typed input is read. Only the channel can answer it. The output says `Asked on the wizard's page: <question>` and `Answered on the page: <label>`, without prompts or options. In unattended mode no page answer is awaited: an unguarded stage question declines. `--answers channel` retains its terminal behavior.

An example, while Transform in place waits:

<!-- described, not captured -->
```json
{
  "schema": "codelead.question/1",
  "id": "q-20261207T003941Z-4f2a9c",
  "run": "codelead modernize next",
  "stage": "in-place",
  "step": "/modernize --transform T3 --next",
  "question": "Apply this patch?",
  "about": [
    "Files: webapp/Web.config (modified), webapp/Global.asax.cs (modified)",
    "Patch check: can_apply",
    "Note: the patch adds a binding redirect for Newtonsoft.Json",
    "The patch check passed with 1 note. CodeLead recommends applying."
  ],
  "kind": "yes-no",
  "answers": [
    { "value": "y", "label": "Yes", "recommended": true },
    { "value": "n", "label": "No" }
  ],
  "recommended": "y",
  "why": "the patch check passed; 1 note to read",
  "hardToUndo": false,
  "consequence": null,
  "terminal": true,
  "askedAt": "2026-12-07T00:39:41.000Z",
  "host": "build-machine",
  "pid": 48213
}
```

| Field | What it holds |
|---|---|
| `id` | The id of this one question. An answer must name it. A new question always has a new id. |
| `run` | The command that asks. |
| `stage` | The stage that asks, or `null` before any stage. |
| `step` | The line that the stage runs, when it is known, such as `/modernize --transform T3 --next`. Otherwise `null`. |
| `question` | The question, without the `[Y/n]` part. |
| `about` | Up to 12 lines on what the question is about: the patch's files and the check's notes, a validation's commands, or the gate's failing line. A longer list keeps its first line and its last lines. A line between them says how many are left out, such as `… 7 more lines are not shown here.` When the question has several first lines of its own, up to six of them stay. A list of files, providers or dependencies is shortened with a count of its own, such as `And 6 more files: …`. |
| `kind` | `yes-no`, `choice`, or `text` (any words). |
| `answers` | Each answer, with its `value` and a short `label`. The recommended one has `"recommended": true`. Empty for `text`. An answer can also say what choosing it implies: `does` (what it does), `leaves` (what it leaves behind) and `loses` (what you lose by it). They are present on the program's own questions: a gate entry that could not be started, the Model stage's questions, the commit of a landing, the changes of no landing, and the rebuild's stop file. An older page ignores them. A terminal prints them on an indented line under each answer. |
| `recommended` | The value that CodeLead recommends, or `null`. |
| `why` | Why it is recommended, or `null`. |
| `hardToUndo` | `true` for a step that is hard to undo. Then nothing is recommended. |
| `consequence` | What that step does, or `null`. |
| `terminal` | `true` when a line typed in the run's terminal answers it too. |
| `askedAt`, `host`, `pid` | When it was asked, and the machine and process that wait for the answer. |
| `advice` | Only on a question about a failure of the machine whose fix CodeLead's own words cannot name: the model's advice, with `source`, `model`, `lines` and `at`, as in [The model's advice](#the-models-advice). It is never one of the answers. An older page ignores it. A terminal prints it under the question: `Advice from the model (<model>). CodeLead did not check it:`, then the lines, indented. |
| `form` | `rebuild-limits` on "Start Build and verify now?": the page shows its limits panel with the question, from the stage's [limits](#build-and-verifys-limits). The answers stay `start` and `later`. `about` says the same in words, in its 12 lines: first how many parts are left, the same count as the panel's, then the limits, the stronger model and every warning, always; the parts' titles, the pace and the estimate where there is room. The titles name first the parts that a run can take. `stronger-model` on "Which stronger model takes over a part the first model cannot finish?": the page shows the stronger model's field, from the view's [stronger model](#the-stronger-model-in-the-view). For **Another model…**, the page first sends `codelead modernize answer rebuildStronger=<provider>:<model>`, then the answer `other`. An older page ignores the form. |
| `answers[].stops` | `true` on an answer that is itself the way to stop here, such as `later`, "Not now: stop here". The page then shows no second Stop beside it. |

The file holds no secret. The question's words, its `about` lines and the advice's lines go through the same secret rules as the audit pack. A remote model's consent names the provider and the model, never a key.

### The answer

`codelead modernize answer --question <ID> <VALUE>` writes the answer to `.codelead/question-answer.json` (`codelead.question-answer/1`). The file holds the question's `id`, the `value`, `answeredAt` and `by`. The waiting run looks for it about three times a second. It takes the first answer that comes: a line typed in its terminal, or this file. Then it removes both files and goes on.

The command refuses an answer, and writes nothing, in these cases:

- the id is not the open question's, because that question was answered already or never asked;
- the run that asked it has ended;
- the value is not one of the question's answers;
- there is no value. No answer is ever chosen for you, and a step that is hard to undo always needs your explicit answer.

### A question whose run ended

A power loss or a killed process can leave `.codelead/question.json` behind. When its process on this machine has ended, nobody waits for the answer. `codelead modernize status` then does not say `waiting for you`. The stage reads `left running by a process that ended`, as for any stage that no process runs. The next run of the program removes the file and says so in a note.

## The stop file

`codelead modernize stop` writes `.codelead/modernization.stop`, with one line: `Stopped by the person at <time> (codelead modernize stop).` The running stage ends `failed` with the problem `<title>: stopped`, and no further stage runs. While the rebuild runs, `stop` also writes the rebuild run's own `.codelead/STOP` in the rebuild. A question that the run waits on is declined within a second, and its file is removed. Nothing is killed.

A stop file is an order to a run that is alive. Say you pressed Stop, then restarted the machine before the part in work ended. The run ended with the machine, and both stop files stay. The next run takes each away before anything else reads it, so the file never stops the new run. It waits until the run that held the lock is gone for certain. Or until that run stayed silent through a check of one or two minutes. It says so in one line: `A stop file left by an earlier run was taken away: that run ended without closing (its last sign of life: <time>).`

Build and verify was `running` and `stopping` then. The next run ends it `failed`, with the problem `Build and verify: stopped`. Its reason says how the run ended: `stopped by the person; then the run of <start> ended without closing (last sign of life <time>)`. Its `interrupted.words` say what was kept: the parts that run accepted, and the part in work, which the next run takes again.

## See also

- [The modernization program](../modernization/the-program.md)
- [The eight stages](../modernization/the-eight-stages.md)
- [`codelead modernize`](../cli/codelead-modernize.md), [`codelead modernize status`](../cli/codelead-modernize-status.md) and [`codelead modernize answer`](../cli/codelead-modernize-answer.md)
- [The Modernize wizard](../extension/modernize-wizard.md)
- [Evidence record format](evidence-record-format.md)
- [Rebuild manifest](rebuild-manifest.md)
