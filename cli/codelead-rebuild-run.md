---
title: codelead rebuild run
description: Run a rebuild's queue without a person, part by part, with limits on parts, time and paid calls, and a dry run that checks first.
kind: reference
area: cli
date: 2026-12-11
---

# codelead rebuild run

**Applies to:** CodeLead 0.1 and later

`codelead rebuild run` runs the rebuild's plan without a person. Each part is composed, validated, walked and judged. A part that CodeLead cannot finish is parked for a person, and the run continues. Run it in the rebuild repository that [`codelead rebuild init`](codelead-rebuild-init.md) made.

## Name

`codelead rebuild run` - Runs the rebuild's queue unattended to its end.

## Synopsis

```console
codelead rebuild run [--target <REPO>] [--lane <AREA>] [--parts <IDS>] [--scope <PREFIXES>]
                     [--until <ID>] [--max-parts <N|all>] [--max-cost-usd <X|none>] [--max-minutes <M|none>]
                     [--until-finished] [--dry-run] [--json]
codelead rebuild run -h|--help
```

## Description

The rebuild's plan is a queue of **parts**: an endpoint of the new API, a screen of the new web application, a prerequisite. See [`codelead rebuild`](codelead-rebuild.md). For each part whose needs are met, the run:

1. **composes** it: a session asks the model for the part's code, as [`/implement`](../chat-commands/implement.md) does;
2. **validates** it with the declared gate (the build and the tests);
3. **walks** it: [the walk](../modernization/walk-and-parity.md) follows the part's journeys on the running application;
4. **judges** it: the part is accepted, repaired, or parked.

When a check fails, the **model ladder** decides what comes next. First a repair round, then an intervention by a stronger model, as the run profile allows. A part that the ladder gives up on is **parked** for a person, with the reason. The run continues with the next part.

The **stronger model** takes a part that the first model cannot finish. Such a part parks, or its walk does not accept it after its repair rounds. The stronger model gets 2 tries, then one intervention. A rebuild gets one by default when it is made: the old application's repair model. See [The stronger model](codelead-rebuild-init.md#the-stronger-model). The run's first line says the ladder:

<!-- described, not captured -->
```output
Ladder: on. First model: lab-server coder-model. Stronger model: remote-provider big-model (the old application's repair model): 2 tries for a part the first model cannot finish, then one intervention on it (effort high; at most 40 turns, $5, 60 minutes), then a person.
```

- **A part that an earlier run parked** is taken by the stronger model by itself, before any new part. Nobody reopens it by hand.
- **Before each part**, the run reads the stronger model again. A change on the page counts from the next part, once its model answers. A model that does not answer is kept out, and said once.
- **A stronger model that does not answer** never refuses the run. The run says `Ladder: off for this run: …`, and its sessions climb no rung. The next run checks it again.
- **No stronger model**: `Ladder: off: no stronger model. A part the first model cannot finish is left for a person, and so is every part that needs it.`

### When a gate runs out of time

A whole command that runs out of time gets one retry of the same command. That retry may fail only on named test timeouts or worker startup. Those files get one further retry alone on one worker. There are at most two extra attempts; the same command never runs three times. A repeated timeout in a test this patch changed can go to repair. A timeout in an untouched file keeps the patch pending; it does not authorize changing that file.

The command limit counts active time measured on a steady clock. A one-second tick detects lateness over three seconds. That excess is recorded as a standstill and excluded from the allowance. The result says both elapsed time and standstill time. The total wait still ends at four times the active allowance. This means eight minutes for a two-minute gate, or sixty minutes for a fifteen-minute dependency install. This allows substantial machine pauses while bounding a command that never finishes. The test runner continues to enforce each test's own timeout.

These command rules also apply to ordinary app builds through the shared validation runner. Run and session minutes, chained run limits, and walk waits use a steady clock. A correction to the display date cannot spend or restore their allowance. Calendar timestamps still identify and display records. Older reports without recorded durations retain their historical display estimate.

Before any patch lands, the patch check refuses a patch that breaks what an accepted part built: an endpoint, a screen's route or a test. The refusal tells the model how to add its change beside that work. See [The rebuild](../modernization/rebuild.md#what-an-accepted-part-built-stays-built).

A part whose own step clicks a control on another part's page can land before that page is accepted. The part is then accepted on what regresses, and waits. Once the page's part is accepted, the run judges the waiting part again by itself, with no model call, before it composes anything else. See [A step has two ends](../modernization/rebuild.md#a-step-has-two-ends).

A part can also land when its own steps wait on a failing step of another part. Then no walk judges it. It is work left, and its lane is not said to have `no work left`. Its line names the part whose step it waits on:

<!-- described, not captured -->
```output
… clients.index:screen: landed, not walked, and no walk judged it: its own step clients.edit-post-3 waits on clients.edit-post-2, which fails, a step of sign-in:screen (…); the run judges it again by itself once that step passes (12.5 min).
```

Once that step passes in the stored walk, the run judges the part again by itself.

> [!NOTE]
> **New to this?** *Unattended* means that nobody answers questions during the run. CodeLead gives each question its recommended answer, yes or no, and records every answer in the evidence records. A person reads the result after the run.

A step that is hard to undo is never answered: the run stops there at once, with the reason and the way out. A question with no recommended answer stops it too. See [Unattended runs and the run lock](../concepts/unattended-runs.md#who-answers).

### The Pro plan

The rebuild is part of the modernization program, which is in CodeLead's Pro plan. On the free plan, the run is refused before it starts, with exit code 1. A rebuild counts as on the Pro plan when its own folder has the plan, or the old application that its manifest names has it. See [Licence and plans](../concepts/licence-and-plans.md).

### The dependency list's approval

The plan is made from the rebuild's [dependency list](codelead-rebuild-dependencies.md), with your changes to it. A rebuild that [`codelead rebuild init`](codelead-rebuild-init.md) made holds `run.dependencies.approval: "required"`. Then the run starts only on an approved list that did not change since. Nobody attends the run, so it asks nobody:

- **Approved, and unchanged:** one note says so, and the run builds.
- **Not approved, or changed since:** with the setting `approveUnattended` off (the default), the run does not start. It calls no model, and exits with 1. Its words say why, and both ways out:

  <!-- described, not captured -->
  ```output
  - The dependency list is not approved: 148 dependencies between 58 parts. Nobody is here to approve it, so the run does not start, and no model was called. Either approve it: read it with codelead rebuild dependencies, then codelead rebuild dependencies approve. Or let a run nobody attends approve it by itself: codelead rebuild dependencies unattended on (run.dependencies.approveUnattended in the rebuild's manifest).
  ```

- **The setting on:** the run approves the list by itself. Its notes and its summary say it in one sentence:

  <!-- described, not captured -->
  ```output
  Note: The dependency list was changed since its approval, and nobody was here: the setting approveUnattended is on, so the run approved it by itself (149 dependencies between 58 parts, hash 3f0c2a91d4b7).
  ```

A rebuild made before approvals existed has no such key. Its run is never stopped or asked. Its dry run says once that the list is not approved, and how to approve it.

### Lanes

A run claims a **lane** (an area of the plan, or the foundations), never a single part. Two clones can run two lanes at the same time. A lane that another clone's run claims is passed by. One run works in a clone at a time, with one walk database.

Without `--lane`, the run takes the foundations while they have work left, then the first lane that nobody claims. `--lane all` takes the foundations, then every lane in the plan's order.

### What the run prints

The run prints one line for each event, and each line starts with the time in UTC. A part starts, and each record of its session is said when it is written. A patch that failed its validation is said when the session goes on to repair it:

<!-- described, not captured -->
```output
… shell:menu (the shell's menu: …), part 6 of 7: started on the compose rung.
… shell:menu: the first patch failed its validation; repairing.
… shell:menu: accepted after 1 repair round (… min, $0.15).
```

A failed repair round reads `<PART_ID>: repair round 1 failed its validation; repairing.` A patch that the session does not repair is said with its stop, such as `<PART_ID>: did not land: …`.

Before the first part, the run prints its notes. An accepted part whose endpoint, screen's route or tests are gone from the code is one of them. The plan plans it again:

<!-- described, not captured -->
```output
Note: <PART_ID> is accepted no more (<RECORD>): its endpoint <METHOD> <ROUTE> is no longer in the code: the part <OTHER_PART_ID> removed it in <RECORD> (checkpoint <COMMIT>); it is planned again, to be rebuilt.
```

The run checks an accepted part again before anything that needs it. The note names the reason when known, such as an edited step, a changed proof answer or an answer missing from the earlier record. Otherwise it says `its steps changed since`.

<!-- described, not captured -->
```output
Note: <PART_ID> is accepted before, <REASON> (<RECORD>): the run judges it again by itself, with no model call, before anything that needs it; if its own steps fail, it is planned again, to be revised in place.
```

A part that the run judges again by itself is said as `<PART_ID> (<TITLE>), part <N> of <M>: judged again by itself, with no model call (…).` The run never makes the same judgement twice. When the plan asks for it again with nothing new, the part is set aside for the rest of the run. It is listed for a person. Something new is a page or a part that the judgement waited on, accepted after it. Then the judgement made after it is a new one, and the run makes it. It does so once for each such acceptance.

### A part set aside

Sometimes a part's session writes no record about it, or the session refuses. Then the run sets the part aside for the rest of the run, and goes on. The reason is the refusal's own words, never the session's last line:

<!-- described, not captured -->
```output
… shell:menu: set aside (0.2 min): the project could not be read Nothing is needed from you now: the run passed it by for the rest of this run, and the next run takes it again.
```

Only the run can settle such a part. The run's summary lists it under **Set aside by the run**, not under the asks.

A part set aside is yours in these cases. Then it is an ask, with its ways on the page:

- **Its reason names what you decide**, such as reopening it.
- **Changes CodeLead has no record of making** are in the rebuild folder, such as an edit of yours. CodeLead checks a finished part again only on code that is saved in a commit, so the part waits on them. The run asks you once, for every part that waits: **Leave them as they are**, **Commit them as they are**, or **Stop the run**. Meanwhile it goes on with the parts that do not need them. It takes your answer at its next part. **Commit them as they are** commits only the files that the ask showed. A change made after the ask is not committed: it stays an open ask.
- **CodeLead could not save the run's work as a commit**, for example because a pre-commit hook of the rebuild refused it. The ask says what to fix, and where: in the rebuild folder. The next run then commits it and checks these parts again. Then come git's own words, quoted.
- **The run is set not to save its work as commits**, because the run profile or the machine sets `CODELEAD_CHECKPOINT_COMMITS` to another value than `1`. The ask says where that setting is.
- **The run before set the same part aside for the same cause.** The ask says how many runs in a row: `set aside in 2 runs in a row, for the same cause: …`. A part is never set aside a third time without a word to you. The count goes back to the last run that took the part. A run in between that did not take it does not end the count.

The two asks about commits have **Let the run go on** as their first way, recommended. Nothing changes, the run goes on, and the parts wait for the next run. The ask is not raised again in that run: its parts show as set aside, with the reason. **Stop the run** is the other way.

### Each landing is committed

When each part lands, the run commits the files its patches changed or created, files CodeLead wrote for that part and its [generated records](../reference/files-and-folders.md#the-rebuild). The plan carries the lane claim and heartbeat. The commit includes the latest walk report available before the checkpoint. It also includes new evidence and records CodeLead completed after an earlier checkpoint in this folder. A repair round after the landing commits every file that the part's patches changed since its last commit. So a round whose commit failed is not lost: the next round's commit holds its files too. When the run cannot tell those files, it commits nothing, and one line says so. It never commits the whole folder.

The run leaves unrelated edits alone, including staged settings, corrections to journeys and edits to older evidence records. A file that `.gitignore` ignores is never forced into a commit: it may hold a secret. A file inside a repository of its own in the folder cannot be committed. Both are named in one line. When git refuses the commit, for example a pre-commit hook, its words are said, and your staged files stay as they were.

git commits a file whole. You may have edited a file and not committed the edit. When a part then commits that same file, your edit can go into the part's commit. If the file returns to its last committed version before the checkpoint, the run leaves it out of the notice. The run names the file in one line, in the commit's message, and in the part's evidence record (`edits_before`):

<!-- described, not captured -->
```output
Committed together with edits that were already in it, not yet committed: web/src/App.tsx.
```

A record names a checkpoint commit only when its own round made that commit.

The run sets `CODELEAD_CHECKPOINT_COMMITS=1` and `CODELEAD_CHECKPOINT_BRANCH=0` for itself, unless the machine or the run profile sets them. So the commits land on the branch that the rebuild is on. On a detached HEAD, the run says so in one line, because its commits then go on no branch.

An older run left its landings uncommitted. Once the run has passed its checks and holds the clone, it commits them first, in one commit that names each part. Then it can judge them again by itself. See [A landing's commit](../modernization/rebuild.md#a-landings-commit).

### The states of a part

The run says each part's state with one plain word: `accepted`, `present`, `landed`, `waiting`, `parked`, `not accepted`, `set aside` or `not settled`. The lines, the summary and the wizard's card use the same word. See [The states of a part](../reference/modernization-state-file.md#the-states-of-a-part).

The run judges a part again by itself in these cases:

- The page of its step's control, or what its step looks for, is built since. For example, the shell's menu now shows the signed-in name.
- Its steps changed, their proof answers changed or were missing from the earlier acceptance, or no walk could reach the steps before.
- Nothing planned has its needs met, and planned parts wait on it. It landed and was not accepted. The judgement offers no repair round, and its record says what keeps the part:

<!-- described, not captured -->
```output
… <PART_ID> (<TITLE>), part 3 of 9: judged again by itself, with no model call (nothing planned has its needs met, and 1 part waits on it (<OTHER_PART_ID>), landed (<RECORD>) and not accepted: judged again by the run itself, with no repair round, to learn what keeps it, the tree as it stands).
```

When that record says that CodeLead's own sign-in check refused the walk's account, the next plan plans the sign-in's endpoint again. No person types `--judge-again`.

- Its walk failed only on steps with no action of their own, which a person completes. See [Steps a person completes](../reference/journeys-format.md#steps-a-person-completes).

A part accepted when the run judged it again is held to the tree it judged. A test that another part's landing changed before that acceptance never plans it again.

Sometimes the model finds nothing to change: the tree already holds what the part asks for. The run then judges the part by the walk of the tree as it stands, with no model call, and composes it no more:

<!-- described, not captured -->
```output
… products.create-post:screen: did not land: the model found nothing to change ("…already satisfies every requirement…"); the plan judges it by the walk of the tree as it stands.
… products.create-post:screen: satisfied: present by the walk of <TIME>: its 1 own step passes (composed 1 time, and the model found nothing to change (…): what the walk observes is there) (7.6 min).
```

When its own steps do not pass, the part is parked after that one session, and the reason says what the walk says. See [Parked parts](../modernization/rebuild.md#parked-parts).

### The limits

A run has three limits: parts, time and paid calls. You set them on the page, before a run and while it runs. The page writes them in the rebuild's settings. The first line of a run names them:

<!-- described, not captured -->
```output
… Limits: all parts, 8 hours, $20 in paid calls; stop file .codelead/STOP; …
```

- **The run reads them before each part.** A change made while it runs counts from its next part. The part in work keeps the limits it started with. The run says the change in one line: `The limits changed: parts 12 → all, cost $20 → $25. They count from this part.`
- **Free work only** lets CodeLead judge a part again and finish saved checks such as a build, tests or a walk. It can also use a model the settings identify as local. It skips a paid step to look for free work farther down the queue. If it cannot tell whether a provider is local, the call waits.
- **Paid calls** count even when the provider reports a cost for an empty answer. A paid call with no known cost can still incur a charge. CodeLead warns before the run about models with no price. For a provider that reports its own costs, it warns if the last run had a paid call without a cost. With a positive cost limit, the run stops after the first such part and asks you. Choose a model CodeLead can price, or run with no cost limit.
- **Time and paid calls count from your go-ahead.** A run that goes on by itself keeps counting them. The parts count each run's own.
- **The run checks counted costs inside a part too.** It checks the remaining amount before each paid step. A paid step is a repair round, the stronger model's try, or a turn of an intervention. When nothing is left, the step does not start. The model call in flight always finishes, because it is paid for already.
- **An intervention needs its allowance left in the run.** Its own limit is `run.models.intervene.maxCostUsd`, $5 by default. When the run has less than that left, the intervention does not start. A cut intervention would be lost work: its files are put back, and the next run pays for it again.
- **The time limit works the same way.** Once it is reached, no repair round and no turn of an intervention starts. An intervention starts only when the run has its own minutes left: `run.models.intervene.maxMinutes`, 60 by default.

To run only the free checks and local work from the start, use `0`. Use `none` to remove the cost limit.

```console
codelead rebuild run --max-cost-usd 0 --max-minutes 45 --lane all
```

A run with money to spend can reach its limit while a call is in flight. That call finishes. Free work continues within the time and parts limits. Once it runs out, the last lines name the next paid step and count the parts that need paid work. Here is what one run with a limit of zero reported.

<!-- described, not captured -->
```output
Free work only. Paid calls so far: $0.00. Free checks finished. Paid work waits. Next paid step: shell:menu (repair).
43 parts judged again at no cost. 2 parts waiting for paid work. Paid calls: $0.00.
```

Once the run has switched to free work, raising the limit cannot restart paid calls. To pay for the next step, start a new run with money left to spend.

For example, the limit is $5, and the paid calls reached $1.74 when the menu needs the stronger model's intervention. The run has $3.26 left, and the intervention may cost up to $5. So it does not start. No model call is made:

<!-- described, not captured -->
```output
… shell:menu: parked (0.2 min); the intervention was not started: the run's cost limit of $5 leaves $3.26, and the intervention needs an allowance of $5 (run.models.intervene.maxCostUsd). Start a run with a higher limit, or lower that bound. Nothing is counted against the part, and its intervention is still to come.
```

- **Nothing is counted against the part.** It is not set aside, and no ask is written for you. The run goes on with the other parts.
- **The way out.** Start a run with a higher limit, and the menu's intervention runs first. Or lower `run.models.intervene.maxCostUsd`, so that the intervention fits in what is left.
- **With enough left, it starts.** With $5 left, the intervention starts. Its $5 limit applies to known costs. When the model has no price, only the turn and time limits bound the intervention.

Three more guards stop a run of a day or more:

- **Parts in a row not built.** After 5 parts in a row that are parked, not accepted or set aside, the run stops. It does not spend more on parts that fail. A part set aside because of the folder's changes does not count.
- **The same unusable answer on 3 parts in a row.** The run stops, and the three parts wait for you. See [Three parts in a row](#three-parts-in-a-row).
- **A model server that stops answering.** The run asks the servers when a session fails on one. It waits for a server that does not answer, and asks again every 2 minutes, for up to 60 minutes. It takes no part and spends nothing while it waits. Stop and Ctrl+C still work. The time limit counts the wait.

### When the model writes no answer

A model server can answer while the model writes no answer text. A reasoning model (a model that thinks before it answers) writes its thinking in a separate channel, the reasoning. It can end with all of its text there. The same request then gives the same answer every time.

So CodeLead says what happened, and asks once more with a changed request. For example, a preflight:

<!-- described, not captured -->
```output
The preflight call: the model ended its answer inside its reasoning (5,641 tokens) and wrote no answer text. CodeLead asks once more, with the least deliberation the server offers (reasoning effort low, thinking off).
```

- **Ended inside its reasoning.** The second call asks for the least thinking that the model server offers. The words say what changes: `reasoning effort low`, and `thinking off` only for a model that takes that switch, such as Qwen.
- **The reasoning used the whole output limit.** The words are `the model used its whole output limit on reasoning (26,000 of 26,000 tokens) and wrote no answer`. The second call also asks for twice the limit, when the model's window has room for it.
- **Nothing came back.** CodeLead does not ask again: nothing tells what to change. A reply that ended on its limit with nothing in it is this case too: the prompt may have filled the model's window.

CodeLead never sends the same request twice. When the call already asked for the least thinking, and no more room can be given, it does not ask again. The session log's `model.error` then says why, in `retry.why`.

CodeLead asks once more only on an OpenAI-compatible server, such as LM Studio or OpenRouter. The Anthropic provider's answers are not asked again here.

When the second answer has no answer text either, the call fails once. Its error names both answers. No third call is made. The session's evidence record keeps the reason in `model_failure`, and the session log keeps both answers. See [Read a failed answer](../how-to/read-a-session.md#read-a-failed-answer).

The second call can also fail in another way. For example, the server answers 400 to every way of asking for less thinking, or the call times out. See [When a server refuses the thinking fields](#when-a-server-refuses-the-thinking-fields). Then the call still fails with the first answer's words, and says in a few words what happened to the second call:

<!-- described, not captured -->
```output
The model returned no response content: the model ended its answer inside its reasoning (5,641 tokens) and wrote no answer text. Asked once more, with the least deliberation the server offers (reasoning effort low, thinking off); that call failed: the server answered it with a 400 error (its own words are in the session log).
```

The run reads it as a failed answer of the part, never as a model that refuses its calls. So a refusal of the changed request never stops the run. The server's own words are in the session log, in `retry.failed` of the `model.error` event. A server that went away before the second call is said as `the server could not be reached`, with the provider and its address.

Not every call is asked once more with thinking off. A call that writes code is not: code written with less thought can look right and still break the app. The patch, the patch retry and the repair keep their own way of asking again instead. They ask once more with the same request, one effort level lower when an effort is set, then with a shorter prompt.

| Kind of call | Asked once more with thinking off? | Why |
|---|---|---|
| The preflight, the plans (the increment plan, the spec and its missing parts, the step's plan), the plan's coverage check, the rule check, the spec draft | Yes | They write a plan or a judgement, not code. A short answer can be checked. |
| `/ask`, the chat, the narration, the testimony check, the layout split | Yes | They write words, not code. |
| The advice after a failure of the machine | No | It is optional help with a time limit of 60 seconds. A second call could go on after the advice gave up. |
| The patch, the patch retry, the repair | No | They write code. They have their own way of asking again, and it was measured. |
| The steps of a new app (the file writer and its retry, the step's patch and its retry, the step's repair) | No | They write code. |
| The intervention (the longer try with tools) | No | It writes code. |

Every kind of call keeps the rest: the words of what happened, the answer in the session log, and the call's cost.

#### A part whose model writes no usable answer

A failed call is one of two things. Either the model itself wrote something, and it could not be used. Or the failure was not the model's: the way to the model, the server, or the request. CodeLead decides which, once, where the call fails. It writes the answer as `class`, in the evidence record's `model_failure` and in the session log's `model.error`. The run reads the session log's.

| `class` | What it means | Counted against the model? |
|---|---|---|
| `reply` | The model wrote something that could not be used. It ended its answer inside its reasoning. Its reasoning used the reply's whole limit. It wrote no JSON after the retry. Or the thinking budget cut its reasoning. | Yes |
| `request` | The request did not fit the model's window. The model never answered it. | No |
| `wait` | The provider cut the call for a while: a rate limit, a busy server, a timeout, the network. | No |
| `refusal` | A lasting refusal: a key refused or not set, no credit, a model not found or not loaded. Also a server that refused the thinking fields in every way sent. | No |
| `unknown` | Nothing says it was the model's. Nothing came back at all, not even reasoning. A server's error of 500 or more. A cut by the wall clock while the server was slow. Any other error. | No |

A request too big for the model's window is said as that, never as the model's answer. Its way out is a smaller request, or a model with a larger window.

A preflight that failed on the model's own answer counts as an attempt at the part. After two such attempts in a row, the part is parked. They must fail the same way: the same call, kind and shape, the same request, the same model.

The page and the summary's ask say it in one sentence: `The model wrote no usable answer for this part, twice in a row, on qwen/qwen3.6-35b-a3b: the model ended its answer inside its reasoning (5,641 tokens) and wrote no answer text.` The advice: `Trying again on the same model will likely end the same way. The stronger model takes this part when one is set.`

- **With a stronger model set**, it takes the part in the same run. But first the first model takes another part, when one is ready. Its answer there tells whether the part or the model server is at fault. See the two examples below.
- **With none**, the part waits for you, and the run goes on with the next part. A later run takes it on the stronger model once you set one. It does not try the first model twice more.

##### Example: one part's model goes round in circles

The first model thinks about the menu for a long time and never writes its answer, twice. The menu is parked. The run does not send it to the stronger model yet:

<!-- described, not captured -->
```output
… shell:menu: parked (3.1 min): parked after 2 attempts that did not land (the last: ev-<ID>, the model ended its answer inside its reasoning (5,641 tokens) and wrote no answer text): a later rule or a person reopens it; held for now: the first model takes another part first, and the stronger model (lmstudio repair-model) takes this one if the first model's answer there is usable.
```

The first model then builds the channel. Its answer was usable, so the server works: the menu was the hard part. Right after that, the stronger model takes the menu, in the same run.

- **The model answered** when the other part landed, failed its build or tests, or had its change refused by the check. Each of these ends the wait.
- **Nothing else ready?** Then the stronger model takes the menu at once. That is when every other part waits on the menu, or the plan has nothing else.
- **Only this run's rows wait.** A part parked by an earlier run, or parked for another cause, climbs as before. When another climb is ready, the run keeps their order instead of holding this part.
- **The run stops while a part waits?** Its summary says the part is held and its climb did not start. Run again to continue. A limit, Stop or `--until` does not lose that part.

A patch call is counted as before. Its failure was always an attempt, and the part parks at the plan's number: 3 unless `run.parking.attempts` says otherwise. When its last attempt failed on the model's own answer, the part is said the same way: `The model wrote no usable answer for this part, 3 times in a row, on <model>: <what happened>.`

When the stronger model writes no usable answer either, the ask says both: `Both models wrote no usable answer for this part: qwen/qwen3.6-35b-a3b: <what happened>; <the stronger model>: <what happened>.` No build or test ran, so it never says that they failed.

A failure that is not the model's is never counted against it. A timeout makes the run wait and take the part again. A server that sends back nothing at all, twice in a row, sets the part aside for this run, as before.

##### Three parts in a row

The same failure on three different parts is more likely the model server or its settings than the parts. So the run stops by itself when the first model writes no usable answer for 3 different parts in a row. The three must fail the same way: the same call, kind and shape, on the same model, with no part built in between.

##### Example: the model server is broken

The server never closes the thinking, whatever it is asked. The first model writes no usable answer for the menu, so the menu waits. The channel ends the same way, so it waits too. Then the player's endpoint ends the same way, and the run stops:

<!-- described, not captured -->
```output
… The model qwen/qwen3.6-35b-a3b wrote no usable answer for 3 parts in a row (the model ended its answer inside its reasoning (5,641 tokens) and wrote no answer text). That is more likely the model server or its settings than these parts. Nothing was sent to the stronger model. Check the server (its thinking setting, its window), then run again; the 3 parts are parked and are taken again when you reopen them.
```

- **No further calls to the stronger model.** When it took any part earlier in the run, the sentence says `Nothing more was sent to the stronger model.` Otherwise it says `Nothing was sent to the stronger model.`
- **When.** Right after the third part's own session parks it. No other part starts.
- **The 3 parts wait for you.** Each one is parked for a person, with an ask. No later run takes them by itself, not even on the stronger model.
- **The way out.** Check the model server first. Then reopen each part: the first model takes it again.
- **With no stronger model**, the words leave out the sentence about it.
- **The stop reason** is `no-usable-answer-in-a-row`. See [Stop reasons](../reference/rebuild-run-summary.md#stop-reasons).

### When a server refuses the thinking fields

Some calls ask a Qwen model for the least thinking. The pins' patch on a local server does, and so does the second call after an answer with no answer text. CodeLead then sends two fields together: `reasoning_effort: "low"` and the switch `chat_template_kwargs: {"enable_thinking": false}`.

Most model servers take the two fields. Some answer them with a 400 error: they take one way to turn thinking off, not both. CodeLead then sends the same call again, changed, and says so in one line:

<!-- described, not captured -->
```output
A call to qwen/qwen3.6-35b-a3b: the server refused the thinking fields together; sent again with the switch alone.
```

- **Only a refusal of these fields.** The server's words must name one of the fields. Or they say `thinking` or `reasoning` as a word of its own, with a word such as conflict, unsupported or invalid. A model's name, a path, a quoted value, or the request quoted back does not count. Any other 400 error goes back as before, after one request. An example is a model that failed to load.
- **First, the switch alone.** The call is sent with `enable_thinking: false` and no `reasoning_effort`.
- **Then, effort none.** When the server refuses the switch too, the call is sent with `reasoning_effort: "none"` alone. CodeLead does this only when the server's list of models names `none` for the model. The reasoning effort set for the call does not matter: thinking off replaces it.
- **The list of models.** CodeLead reads the list it already has from the server. When the list does not hold the model, CodeLead asks the server for it again. When the list does not answer, or still does not hold the model, CodeLead does not ask that server for it again for one minute. It remembers nothing, so a call after that minute tries again.
- **At most two more requests.** Each one is different. CodeLead never sends the same request twice. The second call after an answer with no answer text never sends the first call's request again either.

CodeLead remembers the way that worked, for that server and that model, until CodeLead stops. The next call sends it at once, in one request. A server that takes the two fields gets the same request as before, in one request.

When the server refuses every way, the call fails with the server's words for the first request. CodeLead remembers that too, when the list of models settled it. Either the list named `none` and that was refused too. Or the list holds the model without `none`. The next calls to that server and model then send the two fields once, as before, and get the same words. That error is a lasting refusal (`class` `refusal`): the run tries the part once more, then sets it aside. The same refusal for a second part stops the run.

The session log shows each request sent again: a `model.call.fallback` event, with the server's words. When every way was refused, the call's `model.error` holds `thinkingFieldsRefused`. See [Read a session](../how-to/read-a-session.md#know-the-events-that-matter).

### Run until the plan is finished

`--until-finished` takes away the limit on parts and the limit on time for this command. The cost limit stays. When the queue ends while parts are ready again, another run starts by itself, as long as the last run accepted a part. If the run finishes its free work and waits for a paid step, it cannot start another run by itself. The page offers the same choice, with its warning.

### When the run stops

The run ends at the queue's end, at `--until`, or at the parts or time limit. It also ends when the budget leaves only paid work waiting, when `.codelead/STOP` appears, or on Ctrl+C. A second Ctrl+C stops at once: the summary, the run journal and the run report then say that the run was interrupted.

- **The parts limit and `--until`** let the part that is running finish.
- **Stop, Ctrl+C and the time limit** let the call in flight finish and the run check its work.
- **The cost limit**, once reached by counted costs, stops further paid calls, including retries and turns on a stronger model. [Free work continues](#the-limits).

It also ends when it finds that another run took its lock while it was silent, for example paused or stopped. It ends the same way when its lock file is gone after it was silent for more than 75 seconds. The reason is `lock-lost`, and nothing more is written. See [When a run finds its lock was taken](../concepts/unattended-runs.md#when-a-run-finds-its-lock-was-taken).

A limit's stop says which limit, in its own words:

<!-- described, not captured -->
```output
… This run took 12 parts, its limit, and stops here. 57 parts are left.
```

#### What a part stopped inside looks like

Say you press Stop while the stronger model's intervention works on the menu. The call it is making finishes. Its answer's tool calls are not run, and no further turn starts.

- **What was in flight is checked as usual.** A repair round in flight finishes its build, its tests and its walk. An intervention stopped so is judged by its gate, as one that reached its own limit: the build and the tests, then the walk. Accepted, it is committed. Not accepted, the files it changed are put back.
- **Nothing accepted is undone.**
- **It is not counted against the part.** The part is not set aside, and no ask is written for you. An intervention stopped so is not used up: the next run takes the same intervention again.
- **The run says so**, in its lines, its summary and the top of its run report:

<!-- described, not captured -->
```output
… shell:menu: the intervention (lmstudio repair-model at effort high, 2 turns) did not get it accepted (the person stopped the run (the stop file .codelead/STOP): the call in flight (turn 2) was finished, its tool calls were not run, and no further turn was started; …); the tree was put back; it is not counted against the part, and the next run takes the same intervention again.
… shell:menu: parked (0.4 min); stopped by the person after the call in flight: no further paid call was started, and it is not counted against the part.
… The run stops: the stop file .codelead/STOP was found (and taken away): the run stopped after the call in flight; no further paid call was started.
```

One step is not reached: the composition of a part. Its preflight, its patch and the patch's own retries run to their end once they start. A stop inside them would count as a failed attempt at the part.

### When the machine restarted during a stop

A stop file is an order to a run that is alive. Say you pressed Stop, then restarted the machine before the part in work ended. The run's process ended with the machine. It could not close its files. Its run lock, its stop file and its summary stay as they were.

You do not delete anything by hand. The next run puts it right:

- **The run lock.** No process outlives a restart. The lock keeps the machine's uptime with each heartbeat. An uptime now lower than that is a restart for certain, once the heartbeat is more than a minute old. The lock is then taken over at once. A lock that may be a paused run's is checked first, for one or two minutes. A run that writes its heartbeat in that time keeps it. See [Unattended runs and the run lock](../concepts/unattended-runs.md#the-run-lock).
- **The stop file.** No run is alive to obey it, so the next run takes it away. It says so in its lines, in its run journal and in its summary's notes:

  <!-- described, not captured -->
  ```output
  Note: A stop file left by an earlier run was taken away: that run ended without closing (its last sign of life: 2026-12-13 05:40Z).
  ```

- **The summary.** The summary that still reads `running` is closed with the reason `process-ended`. It ends at the run's last sign of life: the lock's last heartbeat, when it came after the summary's last write. The note names the part that was in work.
- **The parts.** The parts that run accepted stay accepted. The part that was in work was not finished. The next run takes it again.

A stop file written while a run is alive keeps its meaning: that run stops after its model call in flight. A stop file beside a run that may only be paused stays until the check is done. It is taken away only when that run ended. A dry run only notes a stop file that an earlier run left: `A stop file an earlier run left is there (.codelead/STOP), and no run is alive to honour it: a run started now takes it away.`

### Check first

`--dry-run` checks the run profile and lists what would run. It checks four things:

- each role's model server answers with its list of models;
- the walk has its passwords;
- the plan has no blocker;
- the dependency list is approved, when the rebuild requires it.

Nothing is run or written. Run it before every real run. With the setting `approveUnattended` on, the dry run only says that a run started now approves the list by itself. See [The dependency list's approval](#the-dependency-lists-approval).

The dry run prints the same notes as the run, such as `Note: <PART_ID> is accepted no more …`. Its `First:` line names the part that the run takes first. A part that waits to be judged again by itself comes first.

Some parts wait on you to reopen another part. Their steps pass through that part's page, which stands and lacks what the steps click. The dry run names each such part on a `Not taken:` line, with the part to reopen and the command, its reason filled in. A run that ends at the queue's end says the same, and its summary holds the part as a `reopen-page` ask. See [When the walk stops on another part's page](../modernization/rebuild.md#when-the-walk-stops-on-another-parts-page).

> [!WARNING]
> To check what can go ahead without paying for calls, use `--max-cost-usd 0`. A local model can still run.

> [!TIP]
> **For experienced users:** the run profile is the `run` block of `docs/codelead/rebuild/rebuild.json`. It holds the ladder, the day reset and the source of the walk's passwords. See [Rebuild manifest](../reference/rebuild-manifest.md). The run keeps the machine awake while it runs: on macOS with `caffeinate -i -s`, on Windows with the system's own call, from a hidden PowerShell.

## Options

- **`--target <REPO>`**

  The rebuild repository. The default is the current folder.

- **`--lane <AREA>`**

  The lane that the run claims and takes: an area of the plan, `foundations`, or `all`. With `all`, the run takes the foundations, then every lane in the plan's assignment order, one after another. A lane that another clone's run claims is passed by. The default is the foundations while they have work left, then the first lane that nobody claims.

- **`--parts <IDS>`**

  The parts that the run may take, separated by commas, inside its lane. The default is every part of the lane.

- **`--until <ID>`**

  Stops once this part is settled (accepted, or parked for a person), or when the queue has nothing left to do for it.

- **`--max-parts <N|all>`**

  The most parts that the run takes, or `all`. The default is the rebuild's limits, which the page sets. The option holds for this whole run: a change on the page does not apply to it.

- **`--max-cost-usd <X|none>`**

  Set the limit on costs CodeLead can count, in dollars. Use `0` for [free work only](#the-limits) or `none` for no cost limit. Omit this option to use the rebuild's settings.

- **`--max-minutes <M|none>`**

  The longest that the run may take, in minutes, or `none`. The default is the rebuild's limits.

- **`--until-finished`**

  No limit on parts or time for this command, and runs go on by themselves. See [Run until the plan is finished](#run-until-the-plan-is-finished). It is refused with `--max-parts`, `--max-minutes`, `--parts` or `--until`.

- **`--scope <PREFIXES>`**

  The plan's scope: feature ids or prefixes, separated by commas. It is the same scope that `/modernize --next --scope` takes.

- **`--dry-run`**

  Checks the run profile and lists what would run. Nothing is run or written.

- **`--json`**

  Prints one JSON object for each event, in place of words.

## Examples

- Check the run before you start it. Here the plan still has blockers, and the model server does not answer:

  ```console
  codelead rebuild run --dry-run
  ```

  ```output
  04:16:32Z The run is refused; nothing was run:
  - The plan has 36 blockers: nothing is composed until they are resolved.
  - the extraction gate: unexplained-orphan: entry-point account.confirm-email is neither live nor dead: …
  …
  - The model of the default role, the preflight role, the architect role, the repair role does not answer: lmstudio (http://127.0.0.1:9/v1) answered no list of its models (Could not connect to lmstudio at http://127.0.0.1:9/v1. If this is LM Studio, make sure it is open and the Local Server is running.).
  ```

- A dry run that passes. This output is described from CodeLead's code and tests:

  ```console
  codelead rebuild run --dry-run --lane products --max-parts 5
  ```

  <!-- described, not captured -->
  ```output
  Dry run: the checks passed; nothing is run or written.
  Model: the default role, the preflight role, the architect role: lmstudio qwen/qwen3.6-35b-a3b.
  Ladder: …
  Acceptance: …; passwords from …; day reset: node scripts/reset-sample-seed.mjs; 8 repair rounds at most per session.
  Limits: 5 parts, 8 hours, $20 in paid calls; the run reads them again before each part.
  Lane: products; 14 parts in products.
  First: …
  Then, in the plan's order as their needs are met (5 parts of 14: the parts limit cuts the rest):
    1. products.create-get:screen: …
  …
  The run would stop …
  ```

- Run the products lane, with a cost limit of $5:

  ```console
  codelead rebuild run --lane products --max-cost-usd 5
  ```

  <!-- described, not captured -->
  ```output
  …
  This run's paid calls reached $5.10, its limit of $5. It stops here; the call in flight was finished, and no further paid call was started. Free checks finished. Paid work waits. Next paid step: <PART_ID> (composition).
  …
  ```

  The run prints one line for each event, then where the run summary is: `.codelead/rebuild-run-<stamp>.md` and `.json`.

- Stop a run from another terminal. The model call in flight finishes first, and no further paid call starts:

  ```console
  touch .codelead/STOP
  ```

  <!-- described, not captured -->
  ```output
  The run stops: the stop file .codelead/STOP was found (and taken away): the run stopped after the call in flight; no further paid call was started.
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The run ended: the queue's end, `--until`, a limit, a guard of long runs, or the stop file. A dry run whose checks passed. |
| `1` | The run was refused, or stopped on a blocker, a held port or no progress. Also a folder without the Pro plan. |
| `130` | Ctrl+C. The model call in flight finished first. |

## Files

The live `.codelead/run-report.html` names the active part as **In work** both at the top and in its table, even before the first session finishes. Its totals count that part separately from pending work. Every part touched during the run has a row, including a part judged again that was absent from the starting list. The top line counts accepted parts and parts present by the walk. Rows with warnings can also include parts not walked or waiting on another page; the table explains this.

The report keeps two numbers apart when they differ:

- **What this run accepted.** For example, `This run: 50 of 64 parts left accepted (48 finished, 2 not finished yet) · 52 taken`.
- **What the plan counts as finished.** An accepted part can still need something. The plan then counts it with the parts left.

In the bar, such a part is under `accepted in this run, not finished yet`. A part from an earlier run is under `accepted before this run, not finished yet`. The part's row says what it needs:

| The row says | What it means |
|---|---|
| `Accepted · waits on another part` | Some of its steps need a part that is not done yet. |
| `Accepted · waits on you` | You decide something first. An endpoint that reads no data yet can be one of these. |
| `Accepted · to check again` | A new check is owed, for example after the walk rules changed. |
| `Accepted · for the stronger model` | The stronger model takes it next. |
| `Accepted · held by the plan's blockers` | The plan has a blocker that you resolve first. |
| `Accepted · not finished yet` | A run can take it now. |

When a gate did not pass, the part's row says what that means and who acts next. Often a run takes the part again by itself. When the part waits for you, the row says so. For a part that the run set aside with a question for you, it says `Set aside · waits on you`.


| File | What the run does with it |
|---|---|
| `docs/codelead/rebuild/rebuild.json` | Reads the manifest and the run profile. Reads the limits again before each part. |
| `docs/codelead/rebuild/rebuild-plan.json`, `.md` | Reads the plan, and writes the claims and the parts' states. |
| `.codelead/rebuild-run-<stamp>.json`, `.md` | Writes the run summary: each part, its outcome and its state's word, its cost, the asks for a person, the parts set aside, and the accepted parts whose work no longer holds in the code. It is updated as the active part changes steps and when its session ends. While running, its Parts row says In work and names the current step. |
| `.codelead/STOP` | Stops the run after the model call in flight when this file appears, inside the part that is running too. The run removes it. One that an earlier run left (it ended with the machine) is removed by the next run, with a note. |
| `.codelead/evidence/ev-*.json` | Each part's session writes its evidence records. |
| `docs/codelead/parity/` | The walks write their reports here. |
| The rebuild's source files | The parts' patches change them. |

## See also

- [The rebuild](../modernization/rebuild.md)
- [`codelead rebuild init`](codelead-rebuild-init.md): the step before.
- [`codelead rebuild`](codelead-rebuild.md): print the plan and its lanes.
- [`codelead rebuild-report`](codelead-rebuild-report.md): the progress report of the run.
- [`codelead parity`](codelead-parity.md): the gate for calling the rebuild finished.
- [Use a stronger model for repairs](../how-to/use-a-stronger-model-for-repairs.md)
- [Stop and resume work](../how-to/stop-and-resume.md)
