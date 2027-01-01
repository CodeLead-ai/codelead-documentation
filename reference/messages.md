---
title: Messages and what to do
description: The stops and the main refusals of CodeLead, word for word, grouped by where they come from - the patch check, the gate, the repair loop, composed requests, models, the modernization program, the licence and the board - with what each means and the way out.
kind: reference
area: reference
date: 2026-12-19
---

# Messages and what to do

**Applies to:** CodeLead 0.1 and later

CodeLead says why it stopped, and what you can do next, every time. This page lists the main messages word for word, grouped by the part of CodeLead that writes them. Look up the words that you see, read what they mean, and take the way out. In the words, `<…>` stands for a part that changes, such as a file name.

> [!NOTE]
> **New to this?** A *stop* is a run that ended before its goal. A stop is not always a failure: "You declined the patch; nothing changed" is your own choice. See [Results and stops](../concepts/results-and-stops.md), and [Fix a stop](../how-to/fix-a-stop.md) for the steps of each case.

## How a message is built

Every command ends with a **result**: a headline, a few facts, and the way on. In a terminal, it is the last line, such as `✖ Validation failed: tests exited 1; next: /repair`. In the extension and in the [session protocol](session-io-protocol.md#the-command-result), it is a card. A stop that needs you is also a **problem**: a title, the reason, the ways out and a **Retry**.

The result's outcome says what kind of end it is:

| Outcome | Meaning |
|---|---|
| `passed` | The verdict is a pass. |
| `failed` | The verdict is a failure, or the job could not be done. |
| `stopped` | It stopped short of its job: you answered no, or a step must come first. Not a failure. |
| `done` | A command with no verdict did its job. |
| `nothing` | There was nothing to do. |

## The patch check

The [patch check](../concepts/the-patch-check.md) reads every patch before it touches a file. Its status is `can_apply`, `cannot_apply`, `unsafe` or `invalid_patch`.

| Words | Meaning | Way out |
|---|---|---|
| `Patch check passed: <n> files can apply cleanly` | The patch fits the files as they are. | `/edit` applies it. `/implement` asks `Apply this patch? [Y/n]`. |
| `The patch check refused the patch: <the first problem>` | A blocking finding. | `/patch --retry` asks for a new patch with the problems. `/patch --show` shows it. |
| `<file>: Hunk 1 does not match current file contents. Tried line <n> and searched nearby/whole file. Expected context line was not found: "<line>".` | The patch was written against another version of the file. | `/patch --retry`. Or make the request name the file's current state. |
| `The patch changes nothing: every hunk leaves its file as it is.` | The model returned a patch with no change. | Say the change more precisely, then `/implement` again. |
| `Unsafe path "<path>": sensitive files are not allowed.` | The patch names a key file, such as `.env`. | Never applied. Keep secrets out of the request. |
| `Unsafe path "<path>": absolute paths are not allowed.` | The patch names a path of the machine. | `/patch --retry`. |
| `Unsafe path "<path>": parent directory segments are not allowed.` | The patch names a path with `..`. | `/patch --retry`. |
| `Unsafe path "<path>": path resolves outside the repository.` | The path leaves the repository. | `/patch --retry`. |
| `Unsafe path "<path>": generated, vendor, or build-output paths are not allowed, including dependency, cache, and session artifact paths.` | The patch edits `node_modules`, `dist`, `bin`, a session folder, and so on. | `/patch --retry`. |
| `<file> is the person's own file, in the folder before this build: read it, never write it. Write your own file under another path.` | In a new-app build or an increment build: the patch creates, replaces, moves or deletes a file that was in the folder before the build. Never applied. | Nothing. The model is asked again with these words. See [What the build may do with your files](../chat-commands/create-app.md#what-the-build-may-do-with-your-files). |
| `<file> is not a file this build created, and the apply question is answered automatically: an automated build never replaces or deletes it. …` | With `--auto`, in a build that listed your files late (it started before this protection) or only in part: the patch changes or deletes a file that the build's records do not account for, such as a file added while the build ran. Never applied. | Nothing. The model is asked again with these words. To change that file, run the step without `--auto` and answer the apply question yourself. |
| `Not changed: <file> is the person's own file, in the folder before this build: …` | A repair that CodeLead runs without a model, such as the removal of an unused import, came to one of your files. It left the file as it is. | Nothing. Fix that file yourself when you want it changed. |
| `No git in this folder: the old bytes of <files> are kept in <folder> before this change (copy a file back from there to undo it).` | The folder has no git, so CodeLead kept each changed file as it was, before the change. | To undo the change, copy the file back from that folder. |
| `<file> is <size> MB: the folder has no git, and CodeLead keeps the old bytes of a file before it changes it only up to 64.0 MB, so this patch is refused. …` | A folder without git, and a file too large to keep a copy of. Never applied. | Put the folder under git first, or change a smaller file. |
| `… a note, it does not block applying` | A note of the change surface: a file outside the files that the request is likely to change. | Read it. You can apply. |
| `[conventions] <file>: <rule>` | A new line does not follow the repository's [conventions](../concepts/conventions.md). A note. | Apply, then fix the line, or `/patch --retry`. |
| `accepted_parts: the patch breaks what the accepted part <part> built (<record>): <what it breaks>. <the way out>` | In a rebuild: the patch removes an endpoint, a screen's route or a test that an accepted part built, or changes what such a test sends or asserts. | Do what the way out says: add the change beside what the part built, and leave that as it is. `/implement` tells its retry the same words. See [The rebuild](../modernization/rebuild.md#what-an-accepted-part-built-stays-built). |

When `/implement` gives up on a patch, it says:

```output
Implementation stopped.

Reason:
Patch check still failed after 2 retry attempts.

Next:
- Review with /patch --show
- Retry manually with /patch --retry if you want
- Adjust the request and run /implement again
```

An `unsafe` patch stops at once, with the reason `Patch check failed with non-recoverable safety or compliance issues.`

## The gate

The [gate](../concepts/validation-and-the-gate.md) runs the build and test commands after a patch applied. See [Validation file](validation-file.md).

| Words | Meaning | Way out |
|---|---|---|
| `Validation passed: <n> commands` | Every command exited 0. | The change lands. |
| `Validation failed: <command> exited <n>` | A command failed. The facts name it, its first error, and how many commands passed before it. | `/repair`, or fix it by hand, then `/validate`. |
| `Validation failed: <command> stopped on the environment: the .NET Framework <version> targeting pack is not on this machine` | The build needs the reference assemblies of that version, and they are not installed (`MSB3644`). No repair runs. A version changed since your last commit is the code's, and a repair can run. CodeLead also says this when it cannot compare, for example without a git repository. | Install the pack, or take it from its NuGet package. See [Build .NET Framework projects on Windows](../how-to/build-on-windows.md#get-the-targeting-pack-of-the-projects-version). |
| `Validation failed: <command> stopped on the environment: the NuGet packages of <project> are not on this machine` | An old project's packages (`packages.config`) are not there, and CodeLead could not restore them. The facts say why. No repair runs. When every missing package was added or changed since your last commit, it is the code's, and a repair can run. CodeLead also says this when it cannot compare, for example without a git repository. | Put right what stopped the restore, such as the network. After 10 minutes, `/validate` tries the restore again. Or build the solution once in Visual Studio, then `/validate` at once. |
| `Note: <project file> reads <package> <version> and packages.config lists <package> <version>: they must agree` | A half-done upgrade: the two files name different versions. No restore can bring the package. It is the code's. | Write the same version in both files, or `/repair`. Then `/validate`. |
| `Note: <project file> reads <file>, which the package <package> <version> does not have: the path changed since the last commit` | The package is on the machine. The project file now asks for a file that it does not have, for example after a change of framework. It is the code's. | Write the path that the package has, or `/repair`. Then `/validate`. |
| `Validation failed: <command> stopped on the environment: the package <package> <version> on this machine is not whole` | The package's folder is there, and a file in it is not. No repair runs. | Delete the package's folder, then `/validate`. A restore alone skips a folder that is there. |
| `Validation failed: <command> stopped on the environment: the database files are newer than the SQL Server or LocalDB of this machine` | Database files were copied from a machine with a newer LocalDB. They are not damaged. | Install that LocalDB version or a newer one, and create the instance again. Or use database files made on this machine. |
| `Validation failed: <command> could not run: <why>` | The tool is missing or blocked, such as MSBuild on a Mac. | Do what `<why>` says, or declare the commands in `.codelead/validation.json`, then `/validate`. |
| `Validation failed: <command> stopped on the environment: <why>` | The environment is not ready, such as the database pins' own database. | Do what `<why>` says. The code is not at fault. |
| `Validation failed: <command> timed out` | The command ran past its time. | `/validate` again: a timeout says nothing about the code. |
| `Validation not run: the answer was no` | You answered no to `Run these commands? [Y/n]`. | `/validate` when you are ready. |
| `No validation commands found` | Nothing to run in this scope. | Declare the commands, or check by hand, then `/validate --override`. |
| `The change was applied, but validation failed: <why>` | `/implement` applied the patch, and the gate failed. | `/repair`. |
| `The change landed: applied to <n> files and validation passed` | Done. | `/pr` opens a pull request. |

## The repair loop

[Repair](../concepts/repair.md) rounds fix what the gate refused.

| Words | Meaning | Way out |
|---|---|---|
| `Nothing to repair: no failed validation in this session` | No failure to repair. | `/validate` first. |
| `Nothing to repair: no patch was applied in this session` | No patch to repair. | `/implement <request>`. |
| `The repair is ready to apply (<n> files); nothing is changed yet` | The repair patch passed its check. | `/edit`, then `/validate`. |
| `The repair produced no patch: <why>` | The model gave no change. | Change something, then `/validate`. Or `/validate --override`. |
| `The repair answer held no usable patch` | The answer could not be read as a patch. | `/repair` again. |
| `The repair patch could not be checked: <problem>` | The check refused the repair patch. | `/repair` again, or fix by hand. |
| `The repair loop stopped: <cycle>` | The loop went round in a circle twice. | See below. |

The words of a cycle:

- `This repair returns <file> to its state after <patch>, which failed with <error>.`
- `The validation is back at the failure after <patch>: <error>.`

After the first cycle, CodeLead asks for one more round, with the history, the cycle named and the scope widened. After a second cycle, it stops for you:

<!-- described, not captured -->
```output
The repair loop stopped for a person.

Reason:
<the cycle> The one more round asked after the first cycle went round again; CodeLead asks no further round.

What each round tried:
- The implementation patch: changed <files> → <command> exited 1: <error>
- Repair 1: changed <files> → …

Next:
- Read the failure and the files it names, fix it by hand, then /validate (a new failure starts the rounds afresh)
- Or say what to change and where: /patch <the change, in which file>
- Or run the request again with a narrower scope
```

## Composed requests: pins and transforms

A pin or an in-place transform is a **composed request**: CodeLead writes the request itself. When one does not land, CodeLead names the **class** of the stop, read from the session's state and records. Three classes are your own choice or wait on the gate: they are `stopped`, never a failure.

| Class | Headline | Outcome | Way out |
|---|---|---|---|
| `model_unreachable` | `The model server of the <role> row did not answer: <provider> at <address>` | failed | `Check the model server: codelead doctor`, then run it again. Nothing changed. |
| `declined_patch` | `You declined the patch; nothing changed` | stopped | `/edit` applies the kept patch. `/patch --show` shows it. Or compose it again. |
| `declined_validation` | `The pins were applied and not validated: the gate did not run` | stopped | `/validate`. A pass lands the increment, and declares the pins' gate entry. |
| `applied_not_validated` | the same, with `The validation did not run: <why>` | stopped | `/validate`. |
| `reply_cut` | `The change did not land: <the reply was cut>` | failed | A smaller request, or a higher cap by its configuration key. |
| `check_refused` | `The change did not land: <the check's problem>` | failed | Run it again. |
| `gate_refused` | `<title>: <n> of <m> tests failed: <test>: <message>` when tests failed, else `<title>: <command> exited <n>` | failed | CodeLead offers `The gate refused <subject>: <failure>. Repair it?` |
| `repair_stopped` | the repair loop's words | failed | As for the repair loop. |
| `gate_not_started` | `Transform <type> was applied; its gate entry '<label>' could not be started` | stopped | Fix what stops it on this machine, then run the same line again: only the gate runs. Or set the entry aside for this landing, with a reason. No repair is offered. |
| `precondition` | the words of what is missing, such as the pins' database | failed | Do what the words say. No model was called. |
| `objection` | the preflight's words: the request cannot be done | failed | Read the objection, and change the request. |

For a transform, the headline reads `Transform <type> was applied and not validated: the gate did not run`.

When you run a pin again over an applied increment that the gate never judged, CodeLead first asks:

```output
An increment is applied and not validated: validate it first? [Y/n]
```

Answer no, and nothing is composed: `An increment is applied and not validated; nothing was composed`. The ways on: `/validate`, or the same command with `--again`.

When you run a pin again over an applied increment that its gate refused, CodeLead first asks `An increment is applied and its gate refused it: run its gate again first? [Y/n]`. Answer no, and nothing is composed: `An increment is applied and its gate refused it; nothing was composed`.

The repair rounds of a composed request, and the pins that cannot run in the test process:

| Words | Meaning | Way out |
|---|---|---|
| `Repair round 3 of at most 4 (2 of the 2 before it moved the failure): <failure>` | The round past the limit, earned because the rounds before it moved the failure. | Nothing. The rounds go on by themselves. |
| `Repair rounds: <k> rounds ran and the failure did not change: the limit of <n> (modernization.repair.rounds) counts the rounds that did not move it.` | The rounds that did not move the failure reached the limit. When some rounds moved it, the line says `did not change in <s> of them`. | Read what each round tried. Fix it by hand, then `/validate`. |
| `Repair rounds: <k> rounds ran: the cap, twice the limit of <n> (modernization.repair.rounds); each moved the failure.` | The rounds reached the cap, twice the limit. | Read the last failure. Fix it by hand, then `/validate`. |
| `Set the <n> failing pins aside and land the <m> that pass? [Y/n]` (`1 failing pin` for one) | A few pins cannot run in the test process, and their repair left no patch. | Enter gives yes: the rest land. See [Pins](../modernization/pins.md#a-pin-that-cannot-run-in-the-test-process). |
| `<m> pins landed; <n> set aside: <test>: <reason>; the walk or the database level may prove it` | The increment landed without the tests set aside. | Read `setAside` in `pin-levels.json`. |
| `Not set aside: <n> of the increment's <m> tests failed, more than half: the request was wrong, not a few facts; nothing is set aside.` | Too many tests failed to set them aside. | Repair the increment, or pin fewer units. |
| `The gate did not pass without them either: the pins set aside are put back as they were; nothing landed.` | The set-aside did not help. | Repair the increment. |

## New apps

These words come from [`/create-app`](../chat-commands/create-app.md) and its build steps.

| Words | Meaning | Way out |
|---|---|---|
| `Planning stopped: the folder holds an existing project` (outcome `stopped`) | A no to the folder question: yours, or the recommended no of `--auto`. A workspace or root folder says `the folder looks like a workspace or root folder`. | Open or create a dedicated folder for the app, then send the request again. |
| `You did not confirm the package, so nothing was run (npm create <package>).` (outcome `stopped`) | You did not answer yes to a template package that is not on the trusted list. | Name the template again and answer `y`, give a trusted template, a folder or a git address, or build without a template. |
| `Automated build: answered no, as CodeLead recommends (<why>).` | `--auto` gave the recommended no to a question. | Read the reason. The command goes on, or stops, as after your own no. |
| `Automated build: the scaffold command failed; retrying it once.` | `--auto` runs a failed scaffold command once more by itself. | Nothing. A second failure gets the recommended no, and the model writes the files. |
| `Automated build: nobody confirmed the manual validation; the step's gates ran instead.` | A step with only a manual check. The step's gates decided it, and its record says `manualValidation: "unconfirmed"`. | Check the step by hand when the build is done. |
| `The automated build stopped: <what the step does>, and nobody is here to answer.` (outcome `stopped`) | An automated build came to a step that is hard to undo, such as `this deletes 4 entries of the target folder`. CodeLead did not answer it. An unattended run says `The unattended run stopped: …`. | Use the setting that the next line names, when it names one. Or run it where a person answers: the same command at the terminal or in the chat asks the question. |
| `The automated build stopped at a question CodeLead recommends no answer to, and nobody is here to choose.` (outcome `stopped`) | A question with no recommended answer, in an automated build or an unattended run. CodeLead does not guess. | Run the same command at the terminal or in the chat, and answer the question. |
| `The automated build did not start: <provider> was not allowed (the answer was no), and <role> uses it.` (outcome `stopped`) | You answered no to the consent for a remote model, asked at the start of `--auto` or `/build-incremental`. `/build-incremental` says `The incremental build did not start: …`. Nothing was sent. | Pick a local model for that role (Settings → Model roles). Or allow remote models without the question, once the code's owner agreed. Or send the command again and answer `y`. |
| `The model wrote no answer (it used its whole budget thinking): trying once more with less reasoning.` | A model call of a build step wrote no answer text. The model used its budget on its reasoning. CodeLead sends the same call once more, with reasoning effort `low`. | Nothing. When the second call fails too, the build stops at that step. |
| `Automated build stopped at step <id> (<title>): the call that writes the step's files failed.` (outcome `failed`) | A model call of the step failed, after its one more try when one was possible. Other calls say `the call that plans the step`, `the call that writes the step's patch` or `the call that repairs the step`. The plan and the steps that landed are kept. | The lines after it name the way out: a setting for less reasoning, another model for the role, then send the request again. The build continues at that step. See [When a model call of a step fails](../chat-commands/create-app.md#when-a-model-call-of-a-step-fails). |
| `A build of this folder is in progress (<n> of <m> steps done): continuing it.` | You sent the request of the build in progress again, as plain words. CodeLead continues the build and does not ask the chat. | Nothing. To ask the chat about the build, use other words. |

## Models and configuration

| Words | Meaning | Way out |
|---|---|---|
| `Could not connect to <provider> at <address>.` `If this is LM Studio, make sure it is open and the Local Server is running.` | The model server does not answer. | Start the server. [`codelead doctor`](../cli/codelead-doctor.md) checks it. |
| `The model of <roles> does not answer: <provider> (<address>) answered no list of its models (…).` | A dry run of [`codelead implement`](../cli/codelead-implement.md) or `codelead rebuild run` asked the model server for its list of models, and got no answer. Exit code 2. | Start the model server, or name a model that answers in `.codelead/config.json`. Then run the dry run again. |
| `The model call failed` | A problem card around the provider's words. | Read the words. When they name a model: `Open Settings → Model roles and pick a listed model`. |
| `The model returned no response content: the model ended its answer inside its reasoning (<n> tokens) and wrote no answer text.` | The model server answered. The model ended by itself, and all of its text was in its reasoning (the text a model writes while it thinks). | These words alone mean that CodeLead did not ask once more inside the call. `retry.why` in the session log's `model.error` says why, for example: the same request would be sent again. A call that writes code is not asked once more inside the call, and its `model.error` has no `retry`. In the build of a new app, CodeLead sends a step's call once more itself, with reasoning effort `low`. Read the answer in the session log ([Read a failed answer](../how-to/read-a-session.md#read-a-failed-answer)). A different request, or another model, can help. |
| `The model returned no response content: the model used its whole output limit on reasoning (<n> of <m> tokens) and wrote no answer.` | The reasoning used all the tokens that the reply could have. | These words alone mean that CodeLead did not ask once more: `retry.why` in the session log says why, as above. Raise the role's `maxTokens`, or load the model with a larger window. |
| `The model returned no response content: <what happened>. Asked once more, with <the change>; that call failed: <how> (its own words are in the session log).` | The second call failed in another way, such as a 400 or a timeout. The error stays the first answer's. | Read the second call's words in the session log, in `retry.failed`. A server that refuses every way to turn thinking off cannot take the second call: use a different request, or another model. |
| `The model returned no response content: the reply ended on a limit after <n> tokens of reasoning, fewer than the <m> tokens allowed (the model's window may have ended it), and the model wrote no answer.` | The reply stopped on a limit before the output limit that CodeLead sent. The model's window is the likely limit: the prompt and the reply did not fit in it together. | Load the model with a larger window, or make the request smaller. `retry.why` in the session log says whether CodeLead asked once more. |
| `The model returned no response content: the reply ended on its limit of <m> tokens with no answer text.` | The reply stopped on its output limit. It held only blank text, and the server did not say that the tokens were reasoning. | As above: a larger limit or window, or a smaller request. |
| `The model returned no response content: the model sent back nothing: no answer text and no reasoning (…)` | The model server answered with nothing at all. | Check the model server with [`codelead doctor`](../cli/codelead-doctor.md), then send the request again. |
| `The model returned no response content: the model sent back nothing: no answer text and no reasoning (finish reason length, 0 tokens; the prompt may have filled the model's window).` | The reply stopped on its limit before the model wrote anything. The prompt likely filled the model's whole window. CodeLead does not ask once more: nothing tells what to change. | Load the model with a larger window, or make the request smaller. |
| `A call to <model>: the server refused the thinking fields together; sent again with the switch alone.` | The model server answered 400 to the two fields that ask for the least thinking, and its words named them. CodeLead sends the same call again with the switch alone. When the server refuses that too and its list of models names `none` for the model, the next line says `the server refused the switch alone too; sent again with reasoning effort none`. That holds whatever reasoning effort the call had. | Nothing. CodeLead remembers the way that worked for that server and model until it stops. When every way was refused and the server's list of models settles it, CodeLead remembers that too: later calls send the two fields once, as before. A run reads the error as any other. See [When a server refuses the thinking fields](../cli/codelead-rebuild-run.md#when-a-server-refuses-the-thinking-fields). |
| `The <call> call: <what happened>. CodeLead asks once more, with <the change>.` | An answer had no answer text. CodeLead sends the call once more, changed: the same request would give the same answer. | Nothing. When the second answer has no answer text either, the error names both answers: `… Asked once more, with <the change>: <what happened the second time>.` |
| `Unable to complete preflight` / `The preflight did not complete: …` | The preflight's model call failed. | As above, then send the request again. |
| `The model wrote no usable answer for this part, twice in a row, on <model>: <what happened>.` | A rebuild part is parked: two of its preflights in a row failed on the model's own answer, the same way on the same model. After 3 patch calls that failed so, the words say `3 times in a row`. | Trying again on the same model will likely end the same way. Set a stronger model: the run takes the part on it. See [A part whose model writes no usable answer](../cli/codelead-rebuild-run.md#a-part-whose-model-writes-no-usable-answer). |
| `Both models wrote no usable answer for this part: <first model>: <what happened>; <stronger model>: <what happened>.` | The stronger model took the parked part and wrote no usable answer either. No build or test ran. | Check both model servers and their thinking settings. Then reopen the part. |
| `The model <model> wrote no usable answer for 3 parts in a row (<what happened>). …` | The run stopped by itself: the same failure on 3 different parts in a row, on the first model. It is more likely the server or its settings than the parts. | Check the server's thinking setting and its window, then run again. The 3 parts stay parked until you reopen them. See [Three parts in a row](../cli/codelead-rebuild-run.md#three-parts-in-a-row). |
| `The model <model> wrote no usable answer for 3 parts in a row, this one among them (<what happened>). …` | The ask of each of those 3 parts. No run takes the part by itself, not even on the stronger model. | Check the model server first. Then reopen the part: the first model takes it again. |
| `<part>: parked … ; held for now: the first model takes another part first, and the stronger model (<model>) takes this one if the first model's answer there is usable.` | The first model wrote no usable answer for this part. The run first checks the model on another part. | Nothing. When that part's answer is usable, the stronger model takes this one next. When it is not, the wait goes on. See [Example: one part's model goes round in circles](../cli/codelead-rebuild-run.md#example-one-parts-model-goes-round-in-circles). |
| `Failed to create greenfield plan` / `Failed to create the increment plan` | The plan of a new app failed, often on the model server. No plan was made. A failure after the plan is made says `Automated build stopped at step …` instead. | `codelead doctor`, start the server, send the request again. |
| `Remote model blocked by privacy settings.` | A role is on a remote provider, and remote models are not allowed. | Allow them in Settings (`privacy.allowRemoteModels`), or set `CODELEAD_ALLOW_REMOTE_MODELS=1`, once the code's owner agrees. |
| `Remote model request cancelled.` | You answered no to sending code to a remote provider. | Nothing was sent. Answer yes to send it. |
| `The automated build stopped: this sends repository snippets to <provider> / <model>, and nobody is here to answer.` (outcome `stopped`) | A consent for a remote model came up while nobody was there to answer. | Set `CODELEAD_ALLOW_REMOTE_MODELS=1`, or `privacy.confirmBeforeSendingRepoContextToRemote` to `false`, once the code's owner agreed. Or run it where a person answers. |
| `CODELEAD_MODEL names <model>, but the <role> role's provider is <provider> (the default role's is <provider>): a generic model variable does not apply across providers.` | The [override rule](environment-variables.md#the-override-rule). Exit code 2. | Unset `CODELEAD_MODEL`, or set `CODELEAD_MODEL_<ROLE>`, or change the role in the file. |
| `The model from the environment was refused` | The same rule, as a problem card in the chat. | The same, then start the chat again. |
| `Anthropic found no such resource (404) for <who>: <detail>` | The model's id is not one that Anthropic knows. | Use a bare id: `claude-sonnet-5-5`, `claude-opus-5-5`, `claude-haiku-5-5`, `claude-fable-5-1`. |
| `The anthropic provider needs a model name: …` | A role on Anthropic names no model. | Set `CODELEAD_MODEL`, `CODELEAD_MODEL_<ROLE>` or the role's `model`. |
| `Invalid config JSON at <path>.` `- <key>: <problem>` | A value of `.codelead/config.json` has the wrong type. | Fix the key that it names. See [Configuration file](configuration.md). |
| `The config at <path> is in a format this CodeLead does not read (schema …)` | The file is from another release. | Update CodeLead, or `codelead init --force`. |
| `CODELEAD_EXTRA_BODY_JSON is not valid JSON: <why>` | The variable holds no JSON object. | Fix or unset it. |

## The modernization program

The [program](../modernization/the-program.md) refuses with `Refused: … Nothing was recorded.`, exit code 2, and changes nothing. A stage that fails or waits carries a problem. See [Modernization state file](modernization-state-file.md#the-problem).

| Words | Meaning | Way out |
|---|---|---|
| `The modernization program is in CodeLead's Pro plan; this folder's licence is missing. Ask for a licence that includes it.` | A command of the program, in a folder without the Pro plan. Exit code 2, and nothing ran. `codelead rebuild run` and `codelead rebuild --plan` exit with code 1. | Bring a licence of the Pro plan into the folder: `docs/codelead/licence.json`. See [Licence and plans](../concepts/licence-and-plans.md). |
| `Refused: There is no CodeLead configuration in this folder (.codelead/config.json): initialize the folder first (codelead init, or Initialize in the extension), then start the program. Nothing was written or run.` | `codelead modernize start` in a folder where CodeLead is not initialized. Exit code 2. | Run [`codelead init`](../cli/codelead-init.md), or select **Initialize** in the extension. Then start the program again. |
| `The modernization program did not start: <provider> was not allowed (the answer was no), and <role> uses it.` | You answered no to the consent for a remote model, at the start of the program in unattended mode. Exit code 2 at the terminal; the outcome `stopped` in the chat. | Pick a local model for that role. Or allow remote models without the question. Or send the command again and answer `y`. |
| `The Explorer needs the password of an account` (problem) | The read stage explores as an account of `--as`, and no password is set for its role. The problem names the variable, such as `CODELEAD_WALK_PASSWORD_CLERK`. Nothing was started. | Set the variable in the environment that the program runs in, or name a credentials file outside the folder with `CODELEAD_WALK_CREDENTIALS`. Then run the read stage again. |
| `The Explorer's sign-in as <role> was not accepted` (problem), or `The Explorer's sign-ins were not accepted` | The read stage's Explorer explored nothing: the application refused the sign-in. The dossier is written and kept. | Try the sign-in in a browser. Check the account and its `CODELEAD_WALK_PASSWORD_<ROLE>`, then run the read stage again. Or skip it: `codelead modernize skip read --reason "<WHY>"`. |
| `The Explorer explored no screen of the application` (problem) | No role reached a screen. The dossier is written and kept. | Open the address in a browser. A sign-in page needs an account: `codelead modernize start --base <URL> --as <ROLE>=<ACCOUNT>`. Or skip the read stage with a reason. |
| `The pins of <project> cannot run on this machine` (problem) | The pins of a .NET Framework project need the .NET Framework runtime or Mono, and this machine has neither. Nothing was asked of the model. | Install Mono, then run the pins again. Or pin the project on Windows. Or declare the pins' commands in `.codelead/validation.json`. |
| `Refused: there is no modernization program here (.codelead/modernization.json): …` | No program in this folder. | `codelead modernize start [--base <url>] [--unattended]`. |
| `Refused: .codelead/modernization.json: the stage <id> has the status "<x>", not one of pending, running, waiting, done, failed, skipped.` | The state file is not valid. | Fix the file, or remove it to start the program again. |
| `Refused: <stage> is not a stage of the program: read, recordings, pins, in-place, model, rebuild-init, rebuild, audit.` | A stage id that does not exist. | Use one of the ids. |
| `Refused: Record the journeys is not skipped: say the recordings are made (or that none will be): codelead modernize continue. Nothing was recorded.` | The recordings are never skipped. | `codelead modernize continue`. |
| `Refused: <stage> has not run (it is pending): a stage is skipped only when it failed or waits for you; …` | Only a stage that failed or waits can be skipped. | Run it first. |
| `Refused: security=maybe: fix-none (…), fix-all (…) or decided (…). Nothing was recorded.` | An answer's value is not one that it takes. | Give one of the values. |
| `Refused: pins=enough: Pin the contracts (pins) has not run (it is pending): pins=enough is taken only while the stage waits for you or failed; …` | `pins=enough` acts on the Pin stage, and only while it waits or failed. | Run the stage first: `codelead modernize run pins`. |
| `Refused: rebuild=enough: Build and verify (rebuild) has not run (it is pending): rebuild=enough is taken only while the stage waits for you or failed; …` | `rebuild=enough` acts on the Rebuild stage, and only while it waits or failed. | Run the stage first: `codelead modernize run rebuild`. |
| `Refused: <key>: not an answer the program takes (rebuildFolder=<folder>, …, pins=enough, rebuild=enough). Nothing was recorded.` | A key that the program does not take. | Use one of the keys that the refusal lists. See [`codelead modernize answer`](../cli/codelead-modernize-answer.md). |
| `Refused: <stage> is skipped already (by the person: <reason>): codelead modernize next goes on.` | The stage was skipped before. | `codelead modernize next`. See [`codelead modernize skip`](../cli/codelead-modernize-skip.md). |
| `Record the journeys` (problem) | The Observe stage waits for your recordings. | Record with the Analyst, then `codelead modernize continue`. |
| `An answer is needed` / `Answers are needed` (problem) | A stage needs an answer. | The problem's `fix` gives the line: `codelead modernize answer <key>=<value>`. |
| `The extraction gate needs your reasons` (problem) | Findings of the extraction gate wait for a reason. | Record them in `extraction-dispositions.json`. See [Extraction dispositions and security waivers](dispositions-and-waivers.md). |
| `The extraction gate does not take CodeLead's reasons` (problem) | CodeLead wrote a reason for each finding of the ASP.NET Identity scaffold, and the gate still holds them: the keys did not meet. This is CodeLead's own defect. A file written by hand ends the same way. | Skip the stage with your reason. A CodeLead whose keys meet the gate's reads the model again when you run the stage. |
| `<n> security findings are decisions for a person` (problem) | Fixing them changes who may do what. | Waive or fix each, then `codelead modernize answer security=decided`. |
| `The rebuild still has CodeLead's default model settings` (problem) | The rebuild folder has the defaults (every role on LM Studio on this machine, no model named), and the old application has settings of its own. | `codelead modernize answer rebuildModels=source`, then run the stage again. Or keep the rebuild's own settings: `rebuildModels=keep`. See [The check before the rebuild's stages](../extension/modernize-wizard.md#the-check-before-the-rebuilds-stages). |
| `The model server of <roles> does not answer` (problem) | A model server that the settings name does not answer its list of models. The reason names the provider and its address. Nothing was made. | Start that server, or put its address right in the settings, then run the stage again. |
| `The key of <provider> is not set` (problem) | The provider's key variable is set nowhere that CodeLead looks: this run's environment, the old application's `.env`, the rebuild's `.env`. No value is shown. | Set the variable in the old application's `.env` or in this machine's environment, then run the stage again. |
| `The rebuild's runs need your yes for a remote model` (problem) | A role of the rebuild goes to a remote provider, and the rebuild's runs are unattended. CodeLead never gives the yes. | Answer the question on the page, in approve mode. |
| `These words are from an earlier CodeLead: run the stage again to see what it needs now (codelead modernize run <stage>).` | `codelead modernize status`: the stage's stored problem was written by another build of CodeLead. | Run the stage again: its card then says what it needs now. |
| `<PART> and <FIRST> propose the same endpoint (<ROUTE>).` (or `screen route`; plan warning `route-conflict`) | Two features propose one route. The later unbuilt part waits on a person, with no composition, repair or stronger-model call; accepted and landed work stays as it is. | Extract the model again, or drop one of the duplicate features, then make the rebuild plan again. The hold clears when the routes differ. Reopening alone does not fix the map. |
| `The rebuild waits for you` (problem) | The rebuild run ended with parts of the plan not accepted, and a person's turn stands between: a parked part, a part landed and not accepted, a part that the model ladder asked about, or a blocker of the plan. The reason first counts the parts that are ready for the next run, then names each turn with its line. | Act on what the reason names in the rebuild, then `codelead modernize run rebuild`. Or go on with what is built: `codelead modernize answer rebuild=enough`. Or `codelead modernize skip rebuild --reason "<WHY>"`. |
| `The rebuild is not finished` (problem) | The rebuild run stopped at a cap, with parts left that it can still take. Nothing in the plan asks a person. | `codelead modernize run rebuild` goes on from what is accepted. Or `codelead modernize answer rebuild=enough`. |
| `the journeys copy docs/codelead/rebuild/journeys.json stands otherwise than the System Model's draft …` (the plan's warning `journeys-draft-moved`) | The System Model's draft changed after `rebuild init` made the rebuild's copy of the journeys. The copy does not change by itself. | In the rebuild: [`codelead rebuild journeys --refresh`](../cli/codelead-rebuild-journeys.md). Review the change with `git diff`, then commit it. |
| `the System Model of <PROJECT> (extracted <TIME>) was extracted by an older reading (…) than this build's (<N>): …` (the plan's warning `model-reading-old`), or `Older reading:` in `codelead modernize status` | The stored System Model is older than what this CodeLead reads in the code. Nothing is extracted again by itself. | In the old application: `codelead modernize run model`, or `codelead model --source . --project <WEB_PROJECT>`. Then, in the rebuild: `codelead rebuild journeys --refresh`. See [The System Model](../modernization/system-model.md#when-codelead-reads-more-than-the-stored-model). |
| `Refused: the draft signs its users in as <X>, and the journeys kept (<IDS>) as <Y>: one spec signs its users in one way, so nothing was replaced. …` | `codelead rebuild journeys --refresh` keeps a journey that signs in another way than the draft. Nothing was written. Exit code 1. | Remove the `note` or the `covers` of a drafted journey, so that the draft replaces it. Or make the kept journeys sign in as the draft does. Then refresh again. |
| `<stage>: stopped` (problem) | You stopped the stage. | Run it again: what it finished is kept. |
| `<stage>: did not finish` (problem) | The process ended before the stage did. | Run the stage again. |
| `This clone is in use: <who>. One run per clone: …` | Another run holds the run lock. | Wait for it, or stop it. A lock with no heartbeat is taken over. |
| `… was stale (this machine restarted after its last heartbeat (<TIME>): it has been up <N> minutes, less than the <M> minutes it had then; …) and is taken over.` | The machine restarted after the run that held the lock last gave a sign of life: its uptime went down. Its process number may belong to another program now. | Nothing: the run goes on. |
| `Checking that the earlier run is really gone: it may only be paused (up to about a minute).` (or `about two minutes`) | The lock's run gave no sign of life for a while, but its process number is alive. The run watches the lock: 75 seconds after 10 minutes with no heartbeat, 135 seconds when only the clock speaks against it. | Nothing: wait. A paused run writes its heartbeat, and this run is refused. |
| `… was stale (no sign of life since <TIME>, and none during a check of <N> seconds: it is taken for ended) and is taken over.` | The lock stayed silent through the check. Its run is taken for ended; it may only be stopped. | Nothing: the run goes on. |
| `No sign of life since <TIME>; the run may be paused, or it ended without closing: a start checks for about a minute first.` (or `about two minutes`) | `codelead modernize status`: nothing is certain about the stage's run. | Wait for the run, or start the stage again: the start checks first. |
| `The run stops: Another run took this folder's lock at <TIME> (…). This run stops here so that two runs do not write the same folder; nothing more is written.` | This run was silent (paused, stopped) long enough for another run to take its lock. The reason is `lock-lost`. The part in brackets, how long this run gave no sign of life, is there only when it was silent. A program says it after `Stopped:`, and adds that the stage's end is not written. | Nothing: the other run has the folder. This run's summary is left to it when that run closed it. |
| `The run stops: This folder's run lock is gone, and this run was silent from <TIME> to <TIME>: another run may have taken the folder meanwhile. …` | The lock file was gone, and this run had written no heartbeat for more than 75 seconds (paused, or held up). Another run may have taken the folder and ended. The reason is `lock-lost`. | Make sure no other run works in the folder, then start the run again. What was built is kept. |
| `Note: before that was found, the run had stopped: <REASON>.` | The run had stopped for another reason after a part (no walk can run, a held port). Then it found its lock taken, and ended as a run that lost it. | Read the reason. Then follow the `lock-lost` line. |
| `This clone is in use after all: <who>. Its run was taken for ended, and wrote its lock again while this run took it over: it is alive. …` | The run that held the lock was silent, so this run took it over. But that run wrote its lock again in the same moment. It is alive. | Wait for that run to end, then start again. |
| `Another run took the rebuild's lock` (problem) | Build and verify stopped with `lock-lost`. The card names the run that holds the lock now: its command, who, the computer, the process number and its start. | Let that run finish. Or stop it: **Stop** on the Modernization page (`codelead modernize stop`) for a program's Build and verify, or Ctrl+C in its terminal. Then **Run it again**. |
| `The rebuild's lock was gone` (problem) | Build and verify stopped: its lock file was gone after the run was silent. | Make sure no other run works in the rebuild folder, then **Run it again**. |
| `The run lock was gone and is written again.` | The run's lock file was removed (a cleanup, a sync tool), and no other run had taken it. The run was not silent. It wrote the lock again, ignored by git again first. | Nothing: the run goes on. |
| `The run lock was gone and could not be written again (<CODE>): it is tried again at the next heartbeat.` | The lock file and its folder were removed, or the folder cannot be written. | Put the folder back, or let it be: the run writes the lock again once it can. |
| `A stop file left by an earlier run was taken away: that run ended without closing (its last sign of life: <TIME>).` | You pressed Stop, and the run ended before it could take its stop file away: a restart, a power loss, a kill. | Nothing: the run goes on. What the earlier run accepted is kept, and its part in work is taken again. |
| `<PART_ID>: <STATE> (<MINUTES> min); stopped by the person after the call in flight: no further paid call was started, and it is not counted against the part.` | You pressed Stop (or Ctrl+C) while a part was in work. Its model call in flight finished; no repair round, try or turn of an intervention started after it. | Nothing: start the run again when you are ready. The part is taken again, and an intervention stopped so is taken again too. |
| `<PART_ID>: <STATE> (<MINUTES> min, <COST>); the run's cost limit of <LIMIT> was reached inside this part (its paid calls: <PAID>, <PART_COST> of it in this part): …` | The run's cost limit was used up while a part was in work. No further paid call started. | Raise the cost limit on the page if you want the run to go on, then start it again. |
| `<PART_ID>: <STATE> (…); the intervention was not started: the run's cost limit of <LIMIT> leaves <LEFT>, and an intervention may cost up to <BOUND> (run.models.intervene.maxCostUsd). …` (or `the run's time limit …`) | The run had less left than the intervention may spend, so it did not start it. No model call was made, and nothing is counted against the part. | Start a run with a higher limit, or lower that bound. The next run with enough left takes the intervention first. |
| `<stage> was interrupted: the run of <START> ended without closing (last sign of life <TIME>) …` | `codelead modernize status`: Build and verify's run ended with no last write. The line says what was kept. | Run the stage again: `codelead modernize run rebuild`. |

In the extension's wizard: "The modernization state could not be read. Check .codelead/modernization.json, then refresh this page."

## The walk

[`codelead walk`](../cli/codelead-walk.md) stops with exit code 2, and records nothing, when it cannot walk honestly.

| Words | Meaning | Way out |
|---|---|---|
| `Nothing answers at <base> (<why>): nothing was walked, the run profile's reset was not run and no walk report was written. Start the application first …, then walk again.` | Nothing answered the walk's one request to `--base`, before the first journey. A report from an earlier walk stays as it was. | Start the application. For a rebuild, start the API and the web application of its run profile. Then walk again. |
| `The journey spec is refused and nothing was walked: The user key "<key>" is not one a placeholder can name: …` | A key of the spec's `users` does not start with a letter, or holds another character than letters, digits and underscores. | Rename the user in `users` and in the steps, for example `clerk_2`. See [Journeys format](journeys-format.md#users). |

## The licence

A licence problem is a warning, and never stops a run. Only the plan gate refuses. See [Licence and plans](../concepts/licence-and-plans.md).

| Words | Meaning | Way out |
|---|---|---|
| `The <feature> is in CodeLead's Pro plan; this folder's licence is <free, missing, invalid: why, or for other repositories (…)>. Ask for a licence that includes it.` | A pro command on a folder without the pro plan. The Analyst checks it, and so do the commands of the modernization program (`The modernization program is in CodeLead's Pro plan; …`). | Ask for a licence with the pro plan. |
| `Licence: the file docs/codelead/licence.json cannot be used (<why>).` | The file cannot be read, is not JSON, or `it changed since it was issued: its signature does not verify`. | Put back the file as it was issued. |
| `Licence: this repository is not among the licence's repositories (<project>).` | The licence names other repositories. | Ask for a licence that lists this one. |
| `Licence: <n> people active in the last 30 days, <n> seats (<n> blocks). Over by <n>. Ask for another block.` | More people ran CodeLead than the seats. | Ask for another block. |
| `Licence ends <date> (<n> days).` / `Licence ends <date> (today).` / `Licence ended <date>. Renew.` | The term ends within 14 days, today, or ended. | Renew. |

## The board

The [board](../pinboard/index.md) refuses a write with `Refused: … Nothing was written.` Each refusal has a code for programs. See [Rules for agents](../pinboard/rules-for-agents.md).

| Words | Meaning | Way out |
|---|---|---|
| ``No board at <dir> (no board.json there). Run `codelead board init` in the repository first.`` | No board in this folder. | [`codelead board init`](../pinboard/cli/board-init.md). |
| `No card #<id> on the board.` | The card does not exist. | Check the id with `codelead board list`. |
| `Refused: <agent> is an agent and may not move a card into <column> (a person's column); an agent may move a card into <columns>. Nothing was written.` | An agent tried a person's column. | Move it to a column that agents may use. |
| `Refused: <who> is an agent; the decision is the person's: an agent writes its recommendation in fields.ask. Nothing was written.` | Only a person decides. | Write the recommendation in `fields.ask`. |
| `Refused: <who> is an agent and may not tag a card for:codelead: the person queues a card for CodeLead; ask in the thread. Nothing was written.` | Only the person gives a card to CodeLead. | Ask the person in the card's thread. |
| `Refused: <who> is an agent and may not set a card's colour: the colour is the person's own mark. Nothing was written.` | The colour mark is the person's. | Leave the colour as it is. |
| `Refused: <what> looks like it holds a secret (a key, a connection-string password or a bearer token); nothing was written. …` | The text holds a secret. | Leave the secret out, and say where it is kept. |
| `Refused: <what> holds a path of this machine outside the workspace (under the home folder); nothing was written. …` | The text holds a machine path. | Cite the file by its path in the repository, or give `--rewrite-paths`. |
| `Refused: <what> names someone the board keeps private (listed in private-names.txt); nothing was written.` | A private name. | Leave the name out. |
| `Refused: card #<id> changed since it was read (…); nothing was written. Read the card again and redo the change.` | Someone wrote the card meanwhile. | Read it again, then write. |
| `Refused: another writer holds the board (.board.lock in <dir>); nothing was written. Retry; …` | Another writer holds the lock. | Retry. |
| `Refused: "<id>" is not a participant of the board (…); add it to board.json's participants first. Nothing was written.` | An unknown participant. | Add it to `board.json`. |

## The session protocol

| Words | Meaning |
|---|---|
| `Dropped a line that is not of the protocol (<why>): <line>` | The host sent a line that is not JSON, or not a known type. |
| `Dropped the answer to <id>: no question is open.` | The answer came after its question closed. |
| `Interrupt: the open question <id> is declined (no answer; nothing is done by default).` | An interrupt answered a yes-no with no answer. |
| `No answer can come (stdin is closed): …` | Standard input ended while a question was open. |

## See also

- [Results and stops](../concepts/results-and-stops.md)
- [Fix a stop](../how-to/fix-a-stop.md)
- [Exit codes](exit-codes.md)
- [Evidence record format](evidence-record-format.md#stop-reasons)
- [The patch check](../concepts/the-patch-check.md) and [Validation and the gate](../concepts/validation-and-the-gate.md)
- [Session protocol](session-io-protocol.md)
- [Troubleshooting](../extension/troubleshooting.md) in the extension


## Rebuild dependency waits

| Message | Meaning | What to do |
| --- | --- | --- |
| `accepted on what regresses … it waits on …` | The contribution is accepted and meets dependent needs. Only its own journey checks remain deferred. | Build the named page; the run judges the waiting part again without composing it. Changed own steps still require their checks. |
| `A circle of deferred journey checks: …` | The named parts' journey checks wait on one another. This is a blocker, not an empty queue. | Correct the journey/model ownership or reopen the page with the actual missing control as the blocker explains. |
| `<N> screens wait on … No screen can be taken now. Other available work does not clear this wait.` | The waiting chain prevents that kind of work from starting, even though unrelated work is available. The run and stage card say it immediately. | Resolve the named wait; running unrelated endpoints alone will not unblock those screens. |
| `Acceptance: the <server> server did not start; trying this tree once more before judging the part. …` | One bounded retry of the application's start, before its failure counts against the part. | If it fails again, read the retained build/start error or readiness timeout and the end of the server log. A held port is not retried. |
