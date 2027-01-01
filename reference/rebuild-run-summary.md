---
title: Rebuild run summary
description: The format of .codelead/rebuild-run-<stamp>.json and .md, codelead.rebuild-run/1 - what an unattended codelead rebuild run did, part by part, session by session, with its cost and why it stopped.
kind: reference
area: reference
date: 2026-12-19
---

# Rebuild run summary

**Applies to:** CodeLead 0.1 and later

An unattended [`codelead rebuild run`](../cli/codelead-rebuild-run.md) builds the parts of a [rebuild](../modernization/rebuild.md) one session after another. When a part starts, at each step inside it, after every session, and at the end, it writes a summary. The summary says what each part came to, and lists every session. It gives the cost on each rung of the model ladder, and the parts that it leaves for a person. The summary is a JSON file and a markdown file with the same stamp.

## The files

| Fact | Value |
|---|---|
| Paths | `.codelead/rebuild-run-<stamp>.json` and `.codelead/rebuild-run-<stamp>.md`, in the rebuild. |
| Stamp | The run's start time in UTC, such as `20261120T060000Z`. |
| Schema | `codelead.rebuild-run/1`, in the JSON file. |
| Beside them | `.codelead/rebuild-run-<stamp>/`: the console of each session. `.codelead/run-journal.json` and `.codelead/run-report.html` follow the parts while the run goes. |
| Written by | `codelead rebuild run`, and the program's Build and verify stage, which runs it. A dry run writes none. |
| In git | No, ignored. `codelead rebuild run` adds the files to `.codelead/.gitignore`. |

The JSON file says `"status": "running"` while the run goes, and `"ended"` at the end. Read it during a run to see how far the run is.

`minutes` is the steady-clock duration rounded to a tenth of a minute for display. New summaries also carry unrounded `durationMs`. Chained time limits share one steady clock across runs and preflights, so short intervals cannot disappear through rounding. Start and end timestamps are calendar dates for display.

## The markdown summary

The line `This run` counts the parts this run accepted. When some of them are not finished yet, it says so: `This run: 50 of 64 parts left accepted (48 finished, 2 not finished yet) · 52 taken`. The whole plan counts the finished ones, and says the others beside them: `45 of 81 parts accepted and finished (2 more accepted, not finished yet)`.

If fewer steps pass at the end, the first line under the title gives the earlier and later pass counts. Both walks must cover the same steps under the same rules and journey specification. The JSON summary keeps those counts in `walkDecline.before`, `after` and `total`.

<!-- described, not captured -->
```markdown
# Rebuild run 2026-11-20 06:00Z

**The whole plan**: 15 of 69 parts accepted and finished · this run: 6 so far · 54 left (1 parked, 38 wait on a part).

This run: 6 of 60 parts left accepted · 7 taken.

All runs: 2, 9 h 12 min, $1.07 · this run: 5 h 40 min, $1.07.

Lanes taken, in order: foundations, clients.

## The numbers

| | |
| Parts taken | 6 |
| Accepted at the first walk | 3 |
| Accepted after repair rounds | 1 |
| Accepted on the repair rung | 1 |
| Accepted by the intervention | 0 |
| Landed, no walk judged it | 0 |
| **Asks: left for a person** | **1** |
| Not settled when the run stopped | 0 |
| Repair rounds | 4 |
| Interventions (accepted) | 0 (0) |
| Sessions | 9 |

## Asks

- `clients.edit:screen` (ladder-ask, board, record `ev-20261120081530-t4n2kx`): the repair rung did not get it accepted.

## Accepted parts whose contract does not hold

A part its walk accepted whose endpoint, screen's route or tests are no longer in the code: accepted no more, planned again to be rebuilt by the next run. The part whose landing removed it is named.

None.

## Cost by model

- local model qwen/qwen3.6-35b-a3b (lmstudio): 22 calls, no charge. By role: architect 13, preflight 9.
- repair model anthropic/claude-sonnet-4.5 (openrouter): 9 calls, $1.07. By role: repair 9.

## Cost per rung of the model ladder

A rung is a step of the model ladder: compose, the repair rung, intervene. A repair round inside a session is counted in that session's row; the column "Of them, repair rounds" counts those calls apart.

| Rung of the ladder | Calls | Of them, repair rounds | Priced | Prompt tokens | Completion tokens | Cost |
…

With the ladder on, a last column, `Model`, names each rung's model: the first model, the stronger model, the intervention's.

## Parts

| Part | Outcome | Sessions | Repair rounds | Interventions | Minutes | Cost | Compose / repair rung / intervene |
…

## Sessions

| # | Part | What | Rung | Minutes | Cost | Records | Console |
…

## Settings

- Ladder: …
  - First model (with its repair rounds): …
  - Stronger model: …
  - Intervention: …
- Acceptance: …
- The walk's passwords: …
- The day reset: …
- Repair rounds per session: at most 8. Clean tree required: yes.
- Limits: 12 parts, 8 hours, $20 in paid calls.
- Paid calls, as the cost limit counts them: $1.07.
- CodeLead's switches for the run: `CODELEAD_SKIP_PREFLIGHT=1`.
```

The sections appear in this order. A section of lanes that wait on other lanes appears only when there is such a wait. The licence's warnings, when the run had any, come first.

**While a part is in work, the part and its step come first,** under the title. For example: `**In work**: the shell's menu (shell:menu): Walking the application: journey 3 of 12, since 04:02:41Z.` The run writes the summary at each step inside a part, so the line says what the run does now. The run report shows the same line first. The line is gone once the part's session ends.

**The whole plan comes first.** Its line is read from the plan's own states, so it counts the parts that every run accepted. A second run never reads as a start from zero. This run's own count comes next, then every run's time and paid calls together. The cost is said only when a model is paid. The same lines are at the top of the run report (`run-report.html`). The rebuild report (`rebuild-report.html`) has the whole plan's line and every run's time and cost, without a run's own count. A summary that an older CodeLead wrote has no such lines.

The first line counts each part being checked again once, whatever the reason. For example, two checks for changed walk rules and four on a restored tree give six checks. For parts accepted before, `plan.rechecking` gives the `total`, how many are `checked` and how many are `pending`. The line names checks without a previous acceptance separately (`otherPending`). A judgement that cannot be made, and called no model, is passed over for this run and retried in the next. It does not count as a failed build, and it raises no repeated-set-aside ask. Explicit questions about personal edits still require an answer.


The numbers table has two more rows when the run had such a part:

- `Accepted when judged again by the run (the page its step acts on accepted since)`: the count of `accepted-judged-again`.
- `Present by the walk of the tree as it stands (nothing to change)`: the count of `present-by-walk`.
- `Accepted on what regresses, its steps waiting on another part's page`: the count of `waits-on-page`.

Two more rows count the accepted parts by what judged them, when the run accepted any:

- `Accepted by their own steps`: the walk judged the part by its own steps.
- `Accepted on what regresses (no step of their own yet)`: no step of the journeys covered the part's request. The walk judged only that nothing regressed. The part's line in the run reads `accepted on what regresses (no step of its own yet)`, never `accepted at the first walk`.

A section `Landed, and no walk judged them` follows the asks when the run left such a part. These parts are not finished: no walk could reach their own steps. Each line says what its steps wait on. For example:

<!-- described, not captured -->
```markdown
- `clients.index:screen`: landed, and no walk judged it (landed, not walked): its own step clients.edit-post-3 waits on clients.edit-post-2, which fails, a step of sign-in:screen (accepted before, its steps changed since: to be judged again); the run judges it again by itself once that step passes.
```

The section of accepted parts whose contract does not hold is always there, with `None.` when every accepted part holds. Each line names the part, the record that accepted it, and what is gone. For example:

<!-- described, not captured -->
```markdown
- `clients.create-get:endpoint` (accepted by `<RECORD>`): its endpoint GET /api/clients/create is no longer in the code: the part clients.create-post:endpoint removed it in <RECORD> (checkpoint <COMMIT>).
```

A section `Reopened by a person` follows it when a person [reopened a part](../modernization/rebuild.md#reopen-a-part) to have it composed again. It lists each such part at the run's start or end: the reopen record and its date, the state before, and the person's reason. It ends with where the part stands now. For example:

<!-- described, not captured -->
```markdown
## Reopened by a person

A part a person reopened to have it composed again. It held work of its own, which stood in the tree until its revision landed. The run takes it like any planned part, and the parts that need it keep their states.

- `sign-in:screen` (`<RECORD>`, 2026-11-24; accepted before, `<RECORD>`): the model read again: ReturnUrl is a hidden field. Now: accepted (accepted by its walk (<RECORD>)).
```

The run also says it before it starts, in a line such as `Note: sign-in:screen was reopened by a person (<RECORD>): planned again by a person (…): …; the run composes it again like any planned part, revising in place what it built.`

## The JSON summary

| Key | Type | What it holds |
|---|---|---|
| `schema` | string | `codelead.rebuild-run/1`. |
| `target` | string | The name of the rebuild's folder. Never a path of the machine. |
| `targetFromSource` | string | The rebuild's folder as seen from the old application's folder, for example `../webapp-rebuild`. Present when the rebuild records where the old application is. |
| `status` | `running` or `ended` | Whether the run still goes. |
| `startedAt`, `endedAt` | string | ISO times in UTC. |
| `minutes` | number | The minutes the run worked so far. A time the machine stood still is not counted. |
| `standstills` | list | Each time the machine stood still while the run went on: `from`, `to`, `minutes` and `words`, such as `The machine stood still from 12:40Z to 15:13Z (153 minutes): not counted.` See [When the machine stands still](#when-the-machine-stands-still). Absent when it never did. |
| `stopped` | object | Why the run stopped: `reason` and `words`. See [Stop reasons](#stop-reasons). |
| `afterRun` | object | What failed after the run, in the stage around it: its walk, parity or its report. `at` and `words`. The markdown says it under the stop, as **Then**. Absent when nothing failed after the run. |
| `options` | object | The command's options: `lane`, `parts`, `until`, `maxParts`, `maxCostUsd`, `maxMinutes`, `untilFinished`, `scope`. `maxParts` may be `all`; `maxCostUsd` and `maxMinutes` may be `none`. |
| `limits` | object | The limits in effect: `parts`, `minutes`, `costUsd` (a number, `all` or `none`), `untilFinished`, `fixed` (the limits that the command line fixed), `window` (`since`, `runs`, `paidUsdBefore`: the go-ahead that the time and the paid calls count from) and `changes` (each change the run took: `at`, `words`). Absent in an older summary. |
| `paid` | object | The paid calls as the cost limit counts them: `usd`, `unpricedCalls` (paid calls that reported no cost) and `unpricedModels`. A local model's calls never count. A call that failed with no answer text still counts, when its provider reported what it cost. `strongerUsd`: of them, the stronger model's and its intervention's, while the ladder is on. Absent in an older summary. |
| `working` | object | While the run goes on, the part in work: `part`, `title`, `since` and `step`, as on the card. See [The step inside a part](modernization-state-file.md#the-step-inside-a-part). Absent between parts and once the run ended. |
| `plan` | object | The whole plan as this summary was written: the same keys as the card's. See [The whole plan on the card](modernization-state-file.md#the-whole-plan-on-the-card). Absent in an older summary. |
| `lanes` | list | The lanes that the run took, in order: `lane`, `parts`, `claimed`, `released`, `branch`, `from`. |
| `laneWhy` | string | Why the run took those lanes. |
| `passedBy` | list | The lanes that `--lane all` passed by, because another clone's run claimed them: `lane`, `why`. |
| `sync` | object | Whether the lanes' claims synced with the remote, its name, and why. |
| `waits` | list | Parts that still wait on a part of another lane: `part`, and `on` with each part, lane and state. |
| `contractsBroken` | list | Every part that an evidence record accepted and whose endpoint, screen's route or tests are no longer in the code, as the run's last plan read it: `part`, `record` (the record that accepted it), `words`, and `by`, the part whose landing removed it, when the commits tell. Empty when every accepted part holds. The plan plans each one again. |
| `reopened` | list | Every part that a person reopened, as the run's first plan and its last read them: `part`, `record` (the reopen), `at`, `reason`, `from` (the state before), `landing`, and `now`, where the part stands when the run ends. Present only when there is one. |
| `settings` | object | `ladder`, `repairsPerSession`, `cleanTree`, `env`, `reset`, `passwords`, `acceptance`: the run's settings, in words. Never a password. In `env`, a name that says it holds a secret (such as `…_KEY` or `…_TOKEN`) shows `<set>` or `<empty>`, never its value. With the ladder on, `rungs`: each rung (`compose`, `repair`, `intervene`) with its `model` and `words`. `ladderOff` (`model`, `why`) when the stronger model did not answer at the run's start, so the ladder is off for that run. `strongerSource` when no stronger model is chosen and the old application has a repair model: the card then offers **Use the stronger model**. A stronger model chosen that does not answer is never offered again: the parked part's advice says that it does not answer now. `landedFirst` (`count`, `words`): the parts that landed with their repair rounds unused, which the stronger model takes first in this run. See [Ladder words](#ladder-words). |
| `ladderChanges` | list | Each change of the stronger model that the run took while it went on: `at`, `words`. Absent when there was none. |
| `paceModels` | object | Resolved identities for `compose`, `stronger` and `intervention`. Present when the identities are known and one configuration covered the run. Pace comparisons use these identities. Older summaries can qualify through `settings.rungs`; unidentified runs and runs with `ladderChanges` are excluded. |
| `held` | list | The parts held on their model when the summary was written. A provider cut their last try short. The next run takes the same try again, whatever ended this run. Absent when there was none. |
| `totals` | object | The counts of the numbers table. |
| `cost`, `costByRung` | object | The cost of all calls, and of each rung: `compose`, `repair`, `intervene`. |
| `repairRoundsByRung` | object | Of each rung's calls, those of repair rounds inside a session: a repair round inside a compose session is counted in the `compose` row of `costByRung`, and here apart. Absent in an older summary. |
| `costByModel` | list | The calls and cost by model, the most calls first. See [A model's cost](#a-models-cost). Absent in an older summary. |
| `asks` | list | Every part that the run leaves for a person. An ask with `from: "earlier-run"` is a part an earlier run left, which this run carries: its words say so, and that a reopen is taken at the run's next part. |
| `parts` | list | Each part that the run took. |
| `sessions` | list | Each session. |
| `files` | object | `json`, `markdown`, `runJournal`, and `runReport` and `rebuildReport` when they were written. |
| `licenceWarnings` | list of strings | The licence's warnings at the start of the run, when there were any. |
| `notes` | list of strings | What the run put right at its start, as it said it: a stop file that an earlier run left, taken away. The markdown lists each as `- Note: …`, and the run journal holds it as a `run_note` of kind `stop-file-left`. Absent when there was nothing. |

### totals

`partsTaken`, `acceptedAtFirstWalk`, `acceptedAfterRepair`, `acceptedOnRepairRung`, `acceptedByIntervention`, `landedNotWalked`, `asks`, `unsettled`, `repairRounds`, `interventions`, `interventionsAccepted` and `sessions`. Each is a whole number. Two more keys are there only when the count is more than 0: `acceptedJudgedAgain` and `waitsOnPages`. Two more are there when the run accepted a part: `acceptedByOwnSteps` and `acceptedOnWhatRegresses`. `acceptedOnOwnOutcomes` is there when a part was accepted on what is its own. `asks` counts this run's asks; `asksFromEarlierRuns` counts those an earlier run left, when there are any.

`asks` is the honest number of a run: every part that a person must look at.

### A cost

| Key | What it holds |
|---|---|
| `calls` | The model calls. |
| `pricedCalls` | The calls whose provider gives a price. A local model's calls are not priced. |
| `promptTokens`, `completionTokens` | The tokens, as the provider counted them. |
| `costUsd` | The cost in dollars of the priced calls. |

### A model's cost

| Key | What it holds |
|---|---|
| `label` | `local model`, `remote model`, or `<role> model` for a remote model whose calls all served one role, such as `repair model`. `model` when the configuration does not say where it is. |
| `model` | The model as the call named it: the configuration's model for its role. `model not recorded` when the call named none. |
| `provider` | The provider as the configuration names it, such as `lmstudio` or `openrouter`. |
| `where` | `local` or `remote`, as the configuration says (`providers.<name>.isRemote`). It is never guessed from a name. `unknown` when the configuration does not say. |
| `calls`, `pricedCalls`, `promptTokens`, `completionTokens`, `costUsd` | As in a cost. |
| `costWords` | The cost in words: `$1.07` when the provider priced the calls. `no charge` only for a local provider that reports no cost. Otherwise `cost not reported`. |
| `words` | One line, such as `local model qwen/qwen3.6-35b-a3b (lmstudio): 22 calls, no charge`. |
| `roles` | Per role, in the order first seen: `role`, `roleNamed`, `calls`, `pricedCalls`, `costUsd`. `roleNamed` is `false` when the call named no role: `role` is then what the call served, such as `preflight`, or `role not recorded`. |

The calls by model and by rung (`costByModel`, `costByRung`) also count a failed call whose provider reported its usage.

### A part

| Key | What it holds |
|---|---|
| `id`, `title`, `kind` | The part, as the plan names it, such as `clients.index:endpoint`. |
| `outcome` | What the part came to. See below. |
| `words` | The outcome in words. |
| `acceptedBy` | For an accepted part: `own-steps`, or `what-regresses` when no step of the journeys covered its request. `own-outcomes` means its own steps passed on what is their own: outcomes on a page that no part of the plan builds were not counted. |
| `state` | The part's state in the plan after the run: `planned`, `accepted`, `parked`, and so on. |
| `sessions`, `repairRounds`, `interventions`, `minutes` | The counts for the part. |
| `cost`, `costByRung` | Its cost, in all and by rung. |
| `records` | The [evidence records](evidence-record-format.md) of the part, in order. |

The outcomes of a part:

| `outcome` | Meaning |
|---|---|
| `accepted-first-walk` | It landed, and the first acceptance walk accepted it. |
| `accepted-after-repair` | Repair rounds made the walk accept it. |
| `accepted-on-repair-rung` | The repair rung of the ladder made the walk accept it. |
| `accepted-by-intervention` | The intervention rung made the walk accept it. |
| `accepted-judged-again` | The run judged it again by itself, with no model call, and accepted it. Its walk had failed only on a step whose control is on another part's page, and that part was accepted since. |
| `present-by-walk` | The model found nothing to change: the tree already held what the part asks for. The walk of the tree as it stands passed its own steps, so it is satisfied, with no landing. |
| `landed-not-walked` | It landed, and no walk judged it. It is not finished. Its `words` say which steps of which part its own steps wait on. The run judges it again by itself once they pass. |
| `waits-on-page` | It landed, and is accepted on what regresses. Its own steps wait on the page that another part builds. The run judges it again once that part is accepted. It is not an ask, unless that part's page stood and lacked what the steps click. Then a person reopens that part, and the summary holds a `reopen-page` ask. |
| `asked` | The ladder asked a person. |
| `refused` | The composition was refused. The run passes the part by for the rest of the run. |
| `repairs-left` | It landed, and its repair rounds were left when the session ended. |
| `parked` | Its attempts ran out, and the plan parked it. |
| `not-accepted` | The walk did not accept it, with the ladder off. |
| `unsettled` | It had not settled when the run stopped. When Stop, Ctrl+C, the time limit or the cost limit stopped it inside its work, its `words` say so, with the amounts: `parked: stopped by the person after the call in flight ($2.44 spent in this part): no further paid call was started, and it is not counted against the part`. |

### An ask

| Key | What it holds |
|---|---|
| `part` | The part. |
| `kind` | `ladder-ask`, `set-aside`, `repairs-left`, `parked`, `not-accepted`, `changes`, `commit-failed`, `commits-off`, `again`, `reopen-page` or `failing-tests`. `failing-tests` is one ask for all the tests of earlier landings that fail, with their parts. A summary written by an older CodeLead may hold `refused`: it is read as a part set aside. |
| `reopen` | For `reopen-page`: each part to reopen, with `why` and `state`. The part's own steps pass through that part's page. The page stood (`state`: `accepted`, `satisfied` or `not-walked`) and lacked what the steps click. `why` says what it lacked. It is the reason that reopen is offered with. Reopening the waiting part does not help. |
| `word` | The part's state in one plain word. |
| `where` | Where the ask is: a card on the board, or a line of the plan. |
| `why` | Why, in words. For a `parked` part, one plain sentence by its cause, such as "CodeLead could not read the model's answer for this part, twice in a row." It never holds a model's raw output or an evidence id. |
| `detail` | For a `parked` part: the gate's own last words, as the plan's table says them. The page folds them behind the person's words. |
| `record` | The evidence record of the ask, when there is one. For a `parked` part, its last attempt's record. |
| `advice` | For a `parked` part: two lines. Is a reopen likely to help now, and is anything lost by waiting. See [A parked part's words](../modernization/rebuild.md#a-parked-parts-words). |
| `from` | `earlier-run`: an earlier run left the part so, and this run did not work on it. The run carries the ask; it is not this run's work. |

### A session

| Key | What it holds |
|---|---|
| `index` | 1, 2, and so on. |
| `part` | The part that the session worked. |
| `action` | `compose`, `judge-again`, `reopen`, `intervene` or `asks`. |
| `rung` | `compose`, `repair` or `intervene`. |
| `startedAt`, `endedAt`, `minutes` | When, and how long it worked. |
| `stoodStill` | The minutes the machine stood still during the session. They are not in `minutes`. Absent when it never did. |
| `cost` | The session's cost. |
| `records` | The evidence records that the session wrote. |
| `refused` | The queue command's refusal, in its words, when it failed. |
| `log` | The session's console, as a person would have read it. |
| `sessionDir` | The session log's folder. |

### Ladder words

`settings.ladder` is the line after `Ladder:`. The example below assumes a priced intervention. If CodeLead has no price for the intervention model, the line gives only the time and turn limits. For a provider that reports costs, the dollar amount applies to reported costs only. Missing costs can leave actual charges higher than the total shown.

The line has three forms:

- **On**: `on. First model: lab-server coder-model; its repair rounds on remote-provider big-model. Stronger model: remote-provider big-model (the old application's repair model): 2 tries for a part the first model cannot finish, then one intervention on it (effort high; at most 40 turns, $5, 60 minutes), then a person`.
- **Off**: `off: no stronger model. A part the first model cannot finish is left for a person, and so is every part that needs it`.
- **Off for this run**: `off for this run: the stronger model (remote-provider big-model) does not answer (…). A part the first model cannot finish is left for a person; the next run checks the stronger model again`.

When the stronger model takes a part, the run's line says so. For example: `taken by the stronger model (remote-provider big-model): it parked on the first model.`

A summary that an older CodeLead wrote says the ladder in its own words.

An ask of the ladder (`ladder-ask`) says in its `why` what the stronger model and its intervention did, in a person's words. When both models wrote no usable answer, it names each model and what happened: `Both models wrote no usable answer for this part: <first model>: <what happened>; <stronger model>: <what happened>.` Its `detail` keeps the ladder's own first line.

A run that stopped on three parts in a row asks about each of them. The ask's `why` starts with `The model <model> wrote no usable answer for 3 parts in a row, this one among them`. Check the model server, then reopen the part. A cause of the tree, the commits or a model never makes such an ask. That cause's own ask covers the part, and the part keeps its place on the ladder.

## Stop reasons

| `stopped.reason` | Meaning | Exit code |
|---|---|---|
| `done` | The queue has no part left. | 0 |
| `until` | The part that `--until` names is settled. | 0 |
| `max-parts`, `max-cost`, `max-minutes` | A limit of the command or of `run.unattended`. | 0 |
| `cost-not-reported` | A paid model's calls report no cost while a cost limit is set, so the run cannot keep the limit. It stops after the part in work. | 0 |
| `not-built-in-a-row` | Parts in a row were not built (5 unless `run.unattended.notBuiltInARow` says otherwise). `stopped.parts` names them. | 0 |
| `no-usable-answer-in-a-row` | The first model wrote no usable answer for 3 different parts in a row, the same way, with no part built in between. The run stops right after the third part's session. `stopped.parts` names the 3 parts. Each one stays parked and gets an ask (`ladder-ask`), so no later run takes it by itself. `stopped.noAnswer` holds the model and its words. See [Three parts in a row](../cli/codelead-rebuild-run.md#three-parts-in-a-row). | 0 |
| `models-gone` | A model server did not answer for the minutes that the run waits (60 unless `run.unattended.waitForModelsMinutes` says otherwise). Only the server of the call that failed is asked, each look at most 15 seconds. | 0 |
| `models-refuse` | A model refused its calls for two parts in a row, with the same words, and the refusal lasts: a key refused (401, 403), no credit (402), a model not found or not loaded (404). `stopped.refusal` holds the model and the provider's own words. | 0 |
| `models-busy` | A model's provider limited its calls, timed out or was busy for as long as the run waits for a model (60 minutes unless `run.unattended.waitForModelsMinutes` says otherwise). The run waited and took the same part again, nothing counted against it. `stopped.busy` holds the model, what it did (`rate-limited`, `timeout`, `busy`) and the provider's last words. | 0 |
| `stop-file` | You wrote `.codelead/STOP`. | 0 |
| `lock-lost` | Another run took the lock while this one was silent: paused, or stopped. Or the lock file was gone after this run was silent for more than 75 seconds. The run stops before its next part and writes nothing it does not own. Its summary gets this reason only while it still reads as the run left it. A summary the other run closed already stays as that run wrote it. `stopped.takenBy` is the other run's lock record (its command, who, the computer, the process number, its start), when the run read one. | 1 |
| `lane-claimed` | Another clone claimed the lane meanwhile. | 0 or 1 |
| `interrupted` | You pressed Ctrl+C. The session in flight finished first. | 130 |
| `blocked` | The plan is blocked. | 1 |
| `port-held` | Another process holds a server's port. | 1 |
| `no-progress` | A session made no progress. | 1 |
| `plan-refused`, `branch-refused` | The plan, or the lane's branch, was refused. | 1 |
| `no-walk` | No walk can run, so no part can be accepted. What the run built so far is kept. | 1 |
| `fault` | An error of the run's own code ended it, outside any session. `words` give the error. What the run built so far is kept, and the summary lists every part it took. | 1 |
| `process-ended` | The run's process ended with no last write: a kill, a power loss, a restart. The next run in the clone closes the summary. It ends at the run's last sign of life: the summary's last write, or the run lock's last heartbeat when later. It says so, and names the part that was in work. | – |
| `restore-failed` | A repair or intervention could not safely take its change back or record the result. The rebuild stops before starting another part. The reason names what to check. | 1 |
| `tree-not-clean` | The run profile asks for a clean tree (`run.unattended.cleanTree`), and the run could not make it clean: its commit of an earlier run's landings failed, or the tree still holds changes. The run stops before any model call. The words name what holds the tree, and the way out. | 1 |

A model call can fail on the model's own answer (`class` `reply`). For example, it ended inside its reasoning, or the thinking budget cut its reasoning. An answer with no answer text is asked once more with a changed request before the call fails. Its words say what happened, for example `the model ended its answer inside its reasoning (5,641 tokens) and wrote no answer text`. See [When the model writes no answer](../cli/codelead-rebuild-run.md#when-the-model-writes-no-answer).

- **A patch call's failure** is an attempt at the part, as before. The part parks at the plan's number: 3 unless `run.parking.attempts` says otherwise.
- **A preflight's failure** is an attempt too. Two in a row, the same way on the same model, park the part. The stronger model takes it when one is set. First, though, the first model takes another part when one is ready. When its answer there is usable, the stronger model takes the parked part next.
- **One such failure never stops the run.** The same failure on 3 parts in a row does: `no-usable-answer-in-a-row`.

Every other failed call is never counted against the model. A timeout or a rate limit makes the run wait and take the same part again. A lasting refusal gets one more try, then the part is set aside. A part whose sessions end twice in a row with its state unchanged and nothing counted against it is set aside for the run. For example, its server sent back nothing at all, or answered with an error that says nothing. A request too big for the model's window is one too. Its cause is `no-progress`, and it counts as not built.

The limits stop the run between sessions: the session in flight always finishes. See [Run profile](run-profile.md#rununattended) and [Exit codes](exit-codes.md).

## When a run ends

A run that ends for any reason writes its summary, its markdown and its report with its end, the reason and every part it took:

- **A stop of the run**: a limit, a guard, Stop, the end of the queue. The reason is in [Stop reasons](#stop-reasons).
- **A fault of the run's own code**: the reason is `fault`, with the error's words.
- **Ctrl+C twice, or a signal that asks the process to end**: the summary is written at once, with the reason `interrupted`. The signals are SIGTERM, SIGHUP, and SIGBREAK on Windows. Its words name the part in work, which was not finished. The servers of the session in flight are stopped. Then the process ends.
- **A kill that gives the process no chance**: a forced end, a power loss, a restart. The next run in the clone, or the check before **Build and verify**, finds the summary that still reads `running`. It closes it with the reason `process-ended`, at the run's last sign of life. That is the summary's last write, or the run lock's last heartbeat when later. It says so in a note, with what was kept: the parts that run accepted, and the part in work, which a run takes again. Sometimes the process that held the clone still lives on this machine. Then it is a paused run, and its summary is left as it is. The note says so.
- **You pressed Stop and restarted the machine**: no process outlives a restart. The lock keeps the machine's uptime, and a lower one now is a restart for certain. So the summary is closed as above. A lock that may be a paused run's is checked for one or two minutes first. The summary is closed only when its run stayed silent. The stop file that the Stop wrote is taken away by the next run. That run says so in one line, and keeps the line in its own `notes`: `A stop file left by an earlier run was taken away: that run ended without closing (its last sign of life: 2026-12-13 05:40Z).`

A signal that comes while the run writes its own end keeps the run's real stop, such as `done`. It never writes `interrupted` over it.

When a step after the run fails in Build and verify, such as its walk or parity, the summary says it too, under `afterRun`.

## When the machine stands still

A machine can stand still while a run goes on. A laptop goes to sleep, or the host of a virtual machine pauses it. The run's minutes count only the time it worked. The time limit, each session's minutes, each part's minutes and the pace leave the standstill out.

The run tells a standstill by two clocks. The machine's clock moves on during a standstill: it is set right when the machine runs again. The process's own clock does not move. The run compares the two every 15 seconds. When the machine's clock moved 2 minutes or more beyond the process's own, the machine stood still that long. A long step that keeps the run busy moves both clocks alike, so it is never taken for a standstill.

The summary, its markdown, the run report and the card say each standstill in a line:

```output
The machine stood still from 12:40Z to 15:13Z (153 minutes): not counted.
```

A gap under 10 minutes can also be the clock set right by a time service. It is not work either, so it is not counted. Its line says only what can be told:

```output
The clock jumped 3 minutes at 09:58Z: not counted.
```

The time limit's words on the card say the sum. When it holds a jump of the clock and a standstill, they say both: `not counting 2 h 36 min the machine stood still or its clock jumped`.

Each entry of `standstills` has `kind`: `standstill`, or `clock-jump` under 10 minutes. A line never names a time before the run's start.

A wait for a model server, and a wait for a busy provider, count the run's own time too. A standstill never uses a wait up. After a standstill, the run asks the server again before a wait may stop it.

Some hosts keep the process's own clock moving while they pause a machine. Such a pause cannot be told from work, and it is counted as work.

## See also

- [`codelead rebuild run`](../cli/codelead-rebuild-run.md)
- [The rebuild](../modernization/rebuild.md)
- [Run profile](run-profile.md)
- [Unattended runs and the run lock](../concepts/unattended-runs.md)
- [Evidence record format](evidence-record-format.md)
- [Files and folders](files-and-folders.md)
