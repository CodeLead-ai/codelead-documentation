---
title: Stop and resume work
description: Stop a command in the chat or in a terminal, know what CodeLead keeps, and continue each kind of work later - a change, a new app, a pin, the modernization program and an unattended run.
kind: how-to
area: how-to
date: 2026-11-20
---

# Stop and resume work

This guide stops CodeLead in the middle of its work, and continues the work later. CodeLead writes its state at every step, so a stop loses little. Each kind of work has its own way to continue: this guide gives the one line for each.

**In short**
- In the chat, **Stop** asks CodeLead to stop after the current step. In a terminal, **Ctrl+C** ends the session.
- The session log, the evidence records and the state of each command stay on disk.
- A change continues with `/session --resume`, and a new app continues when you send its request again.
- The modernization program continues with `codelead modernize run <stage>` or `next`, and an unattended run continues when you start it again.

## Before you begin

- You know what a [session](../concepts/sessions.md) is: one conversation with CodeLead in one folder, with its log.
- You know which command runs: a change (`/implement`), a new app, a pin or a transform, the modernization program, or an unattended run.

## Stop in the chat

1. Select **Stop**. The button says **Stopping…**. CodeLead is asked to stop after the current step.
2. An open question gets no answer. A yes-or-no question is declined, and any other question takes its default.
3. When CodeLead is still busy 3 seconds later, the button becomes **End the session**. Select it to end the session now. A fresh session starts, and the history stays.

A command that cannot be cancelled goes on to its end. The chat then says: `Interrupt: the command in flight cannot be cancelled; it goes on to its end.` See [The chat](../extension/chat.md#stop-and-end-the-session).

## Stop in a terminal

- **A session of [`codelead interactive`](../cli/codelead-interactive.md)**: press **Ctrl+C**. The session ends, and its log closes with the reason `process_exit`. The state of an `/implement` stays as its last step saved it.
- **A pause with a note**: type [`/session --pause`](../chat-commands/session.md) `<note>`. CodeLead saves where the `/implement` stands, with your note, and ends the session:

  ```output
  Paused at ready_to_apply.
  Start CodeLead in this repository again and type /session --resume to continue.
  Exiting CodeLead.
  ```

  When you ran `/edit` or `/validate` by hand after the `/implement` stopped, CodeLead pauses at the stage that those steps left. The line says so, for example `Paused at validation_failed (the /implement stopped at ready_to_apply; the patch was applied and validation failed by hand since).`

- **An unattended run** of [`codelead implement`](../cli/codelead-implement.md) or [`codelead rebuild run`](../cli/codelead-rebuild-run.md): the first **Ctrl+C** stops the run after the card in flight. A rebuild run stops after its model call in flight, and starts no further paid call. A second **Ctrl+C** stops it now, and the exit code is `130`. From another terminal, create the file `.codelead/STOP` in the folder of the run: the run stops the same way.
- **The modernization program**: in a second terminal, run [`codelead modernize stop`](../cli/codelead-modernize-stop.md). The running stage finishes its step in flight, then ends failed, "stopped by the person". No further stage runs.

> [!CAUTION]
> A second **Ctrl+C** in an unattended run can leave the card in flight in **In progress**, with no account on it. Read the card, then move it back to Backlog when it must run again.

## Know what CodeLead keeps

| What | Where | Kept by |
|---|---|---|
| Every line typed and written, every model call, every result | `.codeleadsessions/<session>/` | Every session, as it happens |
| What was asked, what changed, the verdicts | `.codelead/evidence/` | Every run, landed or stopped |
| Where an `/implement` stands | `.codeleadsessions/<session>/implement/state.json` | Each step of `/implement` |
| A new app's plan and its build | `.codeleadsessions/<session>/greenfield/` | Each step of the build |
| Each stage of the modernization program | `.codelead/modernization.json` | Each change of a stage |

A change that was applied stays in your files. CodeLead never undoes an applied patch by itself.

## Continue a change

Start a session in the same folder. CodeLead offers the `/implement` that did not finish:

<!-- described, not captured -->
```output
A paused /implement session exists (session-2026-11-20T04-30-31-668Z, saved 2026-11-20T04:41:02.118Z).
  Request: add a clearCompleted function that removes the done tasks, with a test
  Stopped at: ready_to_apply
  Next: review with /patch --show, apply with /edit, then /validate
  Working tree: the touched files are unchanged.
Continue with /session --resume, or drop it with /session --discard.
```

1. Type `/session --resume`. CodeLead loads the `/implement` and says what comes next.
2. Read the line `Working tree`. When the touched files changed after the stop, CodeLead names them. It also says when git's `HEAD` moved.
3. Do the next step that it names, for example `/edit`, then `/validate`.

To drop the saved `/implement`, type `/session --discard`. Its log and its evidence stay. See [`/session`](../chat-commands/session.md).

## Continue a new app

Send the same request again: the same [`/create-app`](../chat-commands/create-app.md) line, or **Retry** in the chat. CodeLead continues the build in progress, and does not plan again:

<!-- described, not captured -->
```output
A build of this folder is in progress: 3 of 6 steps done, step-4 next.
Continue it with /create-app --auto, one step with /build-step, change it with /plan --revise <what>, or plan anew with /create-app --start-over <request>.
```

- `/create-app --auto <request>` continues from there without stopping.
- [`/build-step`](../chat-commands/build-step.md) builds one step.
- `/create-app --start-over <request>` plans anew. Use it only when you want a new plan.
- An incremental build continues with [`/build-incremental`](../chat-commands/build-incremental.md) and the same request. Every completed increment is already committed.

## Continue a pin or a transform

Run the same line again, for example [`/modernize --pin`](../chat-commands/modernize.md#--pin) `webapp`. CodeLead first looks at what the last run left:

- **An increment applied and not validated**: it asks `An increment is applied and not validated: validate it first? [Y/n]`. Press **Enter**. A pass lands the increment.
- **A pin increment applied, that its gate refused**: it asks `An increment is applied and its gate refused it: run its gate again first? [Y/n]`. Press **Enter**. The gate runs, and the repair rounds follow when it refuses again. Nothing is composed over the pins, so no test is written twice.
- **A patch that you declined**: it offers three choices. `1` applies it, `2` shows it, `3` composes it again. **Enter** gives `2`, which changes nothing.
- **To compose anew on purpose**: add `--again`, for example `/modernize --pin webapp --again`.

### A transform that a restart cut

A transform keeps its **last safe point** on disk as it goes, in `.codelead/safe-point/`. Git ignores that folder. It holds the composed request, the checked patch and the check's result, and which step was reached. Run the same line again (or the stage again), and the transform goes on from there:

| Where it stopped | What the next run does |
|---|---|
| Waiting at `Apply this patch?` | It checks that the files the patch touches are unchanged. Then it asks `Apply this patch?` again, with the same patch and no model call: `The checked patch of 2026-12-05 14:32Z is used again: no model call.` |
| The same, and a file the patch touches changed since | It says so in one line, then composes the patch again. |
| In the middle of the apply | It puts back only the files that patch changed or created, as they were before it. Your other edits stay. Then it asks `Apply this patch?` again. If you edited one of those files after the stop, CodeLead keeps what the file held in `.codelead/set-aside/`, and says where. |
| Applied, and not validated | It validates first: `An increment is applied and not validated: validate it first? [Y/n]`. |
| Applied, and a gate entry could not be started | It runs only the gate, on the tree as it is, and asks nothing first: `The patch of … stays applied since …; its gate stopped on '<label>', which could not be started. The gate runs again on the tree as it is: no preflight, no patch, no model call.` If the patch is no longer in the tree, it composes again. |
| Landed | It does not run the transform again. |

A stop by `codelead modernize stop` while `Apply this patch?` waits keeps the patch too. Your own **no** to the question takes it away: the next run composes again.

**No secret is kept** in that folder. The request and the patch pass through the session log's secret rules. A patch that held a password is kept redacted, and the next run composes it again. A file that holds a secret is not copied: when it cannot be put back from git, CodeLead says so and names the way on.

## Continue the modernization program

1. Run [`codelead modernize status`](../cli/codelead-modernize-status.md). Its last line, `Next:`, names the line to run.
2. Run that line:
   - A stage that you stopped ended `failed`, "stopped by the person". Run it again: [`codelead modernize run`](../cli/codelead-modernize-run.md) `<stage>`. What it finished before the stop is kept.
   - A stage that waits for you: give what it waits for, then run [`codelead modernize next`](../cli/codelead-modernize-next.md). `next` runs a waiting stage again, and never a failed one. A waiting Pin stage and a waiting Rebuild stage are the exceptions: run `codelead modernize run pins` or `codelead modernize run rebuild`, as the `Next:` line says.
   - The recordings stage waits until you say that the recordings are made: [`codelead modernize continue`](../cli/codelead-modernize-continue.md).
3. When a stage must stay behind, go past it with your reason: [`codelead modernize skip`](../cli/codelead-modernize-skip.md) `<stage> --reason <why>`. The stage ends `skipped`, by the person, and `next` goes on.

When the next stage starts, the program first checks what an earlier run left. Each thing that it does is one line that starts with `Before the stage:`:

- A stop file of the rebuild that an earlier `codelead modernize stop` left, with no rebuild run alive, is taken away. The line names the last sign of life of the run it was for.
- A landing that is not committed gets the commit question, once in the run. Only its own files are committed.
- Changes that belong to no landing are named. Before the Pin and Transform in place stages, you are asked once in a run: go on, or stop. An unattended run names them and goes on. Lines that CodeLead itself added to `.gitignore` are named, and never asked about.
- A patch that a stopped transform left applied is named: the stage goes on from it, and runs its gate first.

Nothing is restored, stashed, cleaned or reset. See [Before each stage](../extension/modernize-wizard.md#before-each-stage).

See [The modernization program](../modernization/the-program.md).

## Continue an unattended run

Start the same command again, for example `codelead implement --queue` or `codelead rebuild run`. The run that found the stop file took it away.

A stop file is an order to a run that is alive. Say you pressed Stop, then restarted the machine before the part in work ended. The stop file stays, and no run is alive to obey it. The next run takes it away and says so in one line:

<!-- described, not captured -->
```output
Note: A stop file left by an earlier run was taken away: that run ended without closing (its last sign of life: 2026-12-13 05:40Z).
```

A stop file written while a run is alive keeps its meaning: that run stops after the card, or the model call, in flight. A stop file written after the command started is an order to that command. It is refused before it begins: `A stop file is there (.codelead/STOP): a run stops on it. Take it away to start one.`

The queue takes the tagged cards again, Backlog first. A rebuild run starts from the plan's next part.

## Check that it worked

- `codelead sessions list` shows the earlier session, and `/session --resume` finds its `/implement`.
- `codelead modernize status` shows the stage `running`, then `done` or `waiting`, and no longer `failed`.
- The newest evidence record in `.codelead/evidence/` is the continued run's, with its outcome.

## Details

- **Exit codes.** `130` means stopped by Ctrl+C. See [Exit codes](../reference/exit-codes.md).
- **A crash or a closed terminal** during a modernization stage leaves it `running` with nobody holding the run lock. The next run marks it failed, "did not finish", and keeps what the stage finished.
- **A closed chat tab** ends its session: the extension sends `exit`, and waits up to 5 seconds.
- **One run per folder.** The run lock `.codelead/run.lock` refuses a second run. See [Unattended runs and the run lock](../concepts/unattended-runs.md).

## See also

- [Sessions](../concepts/sessions.md)
- [`/session`](../chat-commands/session.md) and [`codelead sessions`](../cli/codelead-sessions.md)
- [`/create-app`](../chat-commands/create-app.md)
- [`codelead modernize`](../cli/codelead-modernize.md) and [`codelead modernize stop`](../cli/codelead-modernize-stop.md)
- [Fix a stop](fix-a-stop.md)
- [Unattended runs and the run lock](../concepts/unattended-runs.md)
