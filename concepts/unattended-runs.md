---
title: Unattended runs and the run lock
description: Learn how CodeLead works without a person, who answers its questions, how a run is capped and stopped, and why one clone holds one run at a time.
kind: concept
area: concepts
date: 2026-11-25
---

# Unattended runs and the run lock

An unattended run is CodeLead working while nobody answers its questions: overnight, in a scheduled job, or while you do other work. CodeLead gives each question its recommended answer, records every answer, and stops at the caps (the limits) that you set. The **run lock** makes sure that only one such run works in a clone (one copy of the repository) at a time.

**In short**
- Three commands run unattended: [`codelead implement`](../cli/codelead-implement.md), [`codelead rebuild run`](../cli/codelead-rebuild-run.md) and [`codelead modernize`](../cli/codelead-modernize.md) in its unattended mode.
- CodeLead gives each question its recommended answer: yes or no. It does not say yes to everything.
- A run stops at once at a step that is hard to undo, with the reason and the way out. It also stops at a question with no recommended answer.
- A run stops at a cap, at a stop file, or on Ctrl+C. The card that is running finishes first. A rebuild run finishes its model call in flight, and starts no further paid call, inside the part too.
- A run takes the lock `.codelead/run.lock`. A second run in the same clone is refused, with the owner's name.

## Why it exists

Some work is long and repetitive: twenty cards on a board, eighty parts of a rebuild. A person cannot press Enter all night. An unattended run does that work, and it keeps every rule of an attended one. Each change still passes the [patch check](the-patch-check.md) and [the gate](validation-and-the-gate.md), and writes an [evidence record](evidence-records.md). A person reads the result in the morning.

Two runs in one clone would overwrite each other's files: the run journal, the live report, the sessions. The lock prevents this.

## How it works

### Who answers

Nobody types in an unattended run. CodeLead answers each question itself, with the question's [recommended answer](prompts-and-recommended-answers.md):

- **Yes** to "Apply this patch?" when the patch check passed with no blocking finding. **No** when it found a blocking finding.
- **Yes** to "Run validation now?" and "Run these commands?".
- **No** where no is recommended, for example "Continue planning for this folder?" in a folder that holds a project.
- **No** to "Mark validation as manually passed?". No person checked it, so CodeLead never says that a person did.
- **One retry** of a failed scaffold command, by itself. After a second failure, "Retry scaffold command?" gets the recommended no.
- **The default** of each clarifying question of the preflight.
- **The recommended validation scope**, when several were found. The question is not shown. The run says what it took and why: `Nobody is here to choose the validation scope. CodeLead takes the one it recommends of the 4 it found: every touched project (api, web). Reason: 2 projects have changed files; each is validated in turn.`
- **Yes** to "Set the 1 failing pin aside and land the 7 that pass?". A [pin](../modernization/pins.md) that cannot run in the test process is set aside, and its text stays on the evidence record. The run says so: `The unattended run: the failing pins are set aside, as CodeLead recommends (…)`.

Two kinds of question stop the run, because nobody is there to choose:

- **A step that is hard to undo**, such as a question that deletes files. CodeLead does not answer it. The run stops at once, with the outcome `stopped`, the reason and the way out.
- **A question with no recommended answer**. CodeLead does not guess.

A stop at a step that is hard to undo reads like this:

<!-- described, not captured -->
```output
The unattended run stopped: this deletes 4 entries of the target folder, and nobody is here to answer.
■ The unattended run stopped: this deletes 4 entries of the target folder, and nobody is here to answer; next: Run it where a person answers: the same command at the terminal or in the chat asks this question
```

Three questions are asked of a person only, and never in a run. They are the trust of a template package, the recovery menu of a build that stays red, and the chat's offer to run a command. A run declines them.

A composed request (a pin or a transform of a modernization) asks no preflight question. It takes each default and shows the list once as "CodeLead assumed". The evidence record keeps every assumption. See [Prompts and recommended answers](prompts-and-recommended-answers.md).

### The runners

| Command | What it works | Its caps |
|---|---|---|
| `codelead implement --card <id>` or `--queue` | The board's cards tagged `for:codelead`, one session for each card, with up to 2 repair rounds each | `--max-cards`, `--max-minutes`, `--until`, `--repair-rounds` |
| `codelead implement --ready` | The cards the person put in Ready, as the board gives them: each on its own branch and worktree, steered by its "done when", its `mayTouch` and its limit | The card's own `limitMinutes` and `limitMoney`, and `--max-cards`, `--max-minutes`, `--until`, `--repair-rounds` |
| `codelead rebuild run` | The parts of a rebuild's plan: each composed, validated, walked and judged | `--max-parts`, `--max-cost-usd`, `--max-minutes`, `--until`, or `run.unattended` in the rebuild's manifest |
| `codelead modernize start --unattended`, then `next` | The stages of a modernization program, with the recommended answer to each question | The caps of each stage, such as the pins' increments |

### How a run stops

- At its end: no card is left, or the queue has nothing left to do.
- At a cap, such as a number of cards, a time, a cost or a number of parts.
- When a stop file appears: `.codelead/STOP` for `implement` and `rebuild run`, `.codelead/modernization.stop` for the program. [`codelead modernize stop`](../cli/codelead-modernize-stop.md) writes the second one.
- On Ctrl+C. The card that is running finishes first. For `rebuild run`, the model call in flight finishes, and no further paid call starts, inside the part too; a second Ctrl+C stops at once.

### Check first

`codelead implement` and `codelead rebuild run` have a dry run, `--dry-run`, that checks and changes nothing. Both dry runs also check that the model server answers, and refuse with exit code 2 when it does not. Run a dry run before every real run. A dry run of `codelead implement` with an empty queue:

```console
codelead implement --queue --dry-run
```

<!-- described, not captured -->
```output
Dry run of codelead implement --queue: the checks passed; nothing is run or written.
Board: docs/codelead/board.
Model: the default role, the preflight role, the fast strategy, the repair role, the clarify strategy, the architect strategy, the deep strategy: lmstudio (the server's loaded model).
No card is tagged for:codelead outside Ready, In progress, For review and Done: a run would end at once.
Each card: one session driven with /implement --card <id>, then up to 2 repair rounds, then /exit; the session writes the card's trail as codelead.
Caps: no caps; up to 2 repair rounds per card; the stop file .codelead/STOP and Ctrl+C stop the run after the card in flight.
Lock: free: a run started now takes it.
```

### The run lock

A run writes `.codelead/run.lock`. The file names the machine, the process, the person, the command and the start time. For a rebuild, it also names the lane: the area of the rebuild's plan that the run works. The run writes a heartbeat in the file every minute. A second run in the same clone is refused, in words like these:

<!-- described, not captured -->
```output
This clone is in use: codelead rebuild run --lane reports-admin by <your name> on <machine> (pid 4242), started 2026-11-20 01:12Z, its last heartbeat 1 minute ago. One run per clone: wait for it to end, or stop it (a rebuild run stops after its part in flight on .codelead/STOP). A lock with no heartbeat for 10 minutes is taken over.
```

A run that starts reads the lock it finds, and tells two kinds of evidence apart. The lock is removed at a clean end, and on Ctrl+C.

**Certain: the run that held the lock is gone.** The next run takes the lock over at once, and says so in its run journal. This is the case when:

- the lock's process on this machine has ended;
- the machine restarted after the lock's last heartbeat. With each heartbeat, the lock keeps the machine's uptime: how long it has been up. The uptime never goes down while the machine runs. So an uptime now lower than the one in the lock means a restart, and no process outlives a restart. The process number can belong to another program now. This counts only when the heartbeat is also more than about a minute old. A virtual machine restored from a snapshot has a lower uptime too, and its run is alive and writes its next heartbeat within a minute.

**Probable: the run may only be paused**. Its process number is alive. But its heartbeat is older than 10 minutes, or the machine's clock puts its start after the heartbeat. Then nothing is taken over, closed or taken away at once. The next run first says that it checks: `Checking that the earlier run is really gone: it may only be paused (up to about a minute).` It watches the lock:

- for 75 seconds, one heartbeat and a margin, when the heartbeat is older than 10 minutes;
- for 135 seconds, two heartbeats and a margin, when only the clock speaks against the run. Its line then says `up to about two minutes`. A run held up in one long step at that moment may miss one heartbeat.

A paused run writes its heartbeat within that time, and the new run is refused. A run that stays silent is taken for ended, and the new run takes the lock over. It is not proof that the run ended: a stopped or blocked process can stay silent too.

For example, the host of a virtual machine pauses it for two hours. When it runs again, its clock is set forward, and its uptime is not. To the clock, the machine seems to have started after the run's last heartbeat. The run is alive all the same, and it writes its next heartbeat within a minute. The check waits for that heartbeat, so the run keeps its lock.

Say you pressed Stop, then restarted the machine. A lock written by this CodeLead keeps the uptime, so the restart is certain and nothing waits. A lock written by an earlier CodeLead has no uptime: the next run checks it first.

> [!NOTE]
> On Windows, **Shut down** with fast startup may not reset the uptime. A restart is then not certain, and the next run checks the lock first. That is the safe side.

### When a run finds its lock was taken

A run that was taken for ended may still be alive. Its process was stopped, or its virtual machine was paused for longer than the check. When it goes on, it writes its heartbeat, and finds another run's name in the lock. It has lost the folder. It starts nothing new: it ends the part in work, then stops with the reason `lock-lost`. Its line starts with `The run stops: Another run took this folder's lock at` and the time. It says from when to when this run gave no sign of life, and ends with `nothing more is written`.

For example, a rebuild runs in a virtual machine, in a folder that its host shares with it. The host pauses the virtual machine for three hours. Meanwhile a run started on the host checks the lock, sees no heartbeat, and takes it over. When the virtual machine runs again, its run finishes the part in work, finds the lock taken, and stops. Two runs do not go on writing one folder.

It never closes, rewrites or takes away anything of the other run: its lock, its stop file, its summary. It writes its own summary with the reason `lock-lost` only when the summary still reads as it left it. A summary the other run closed already is left as that run wrote it. From the moment it finds the loss, the part in work writes no more steps, notes or progress. In a modernization program, the stage in flight writes no end into the state file. A stop file there stays for the run that holds the folder.

The run also reads its lock when it stops for another reason after a part, for example when no walk can run. If the lock was taken meanwhile, the run ends as one that lost it. Its earlier reason is said in a note: `Note: before that was found, the run had stopped: …`. When the process is asked to end (a log-off, a closed window), the run reads its lock first too. After a loss, it writes no end into the run journal and no run report.

A few writes from inside the part can still land after the loss, because they were already under way. They are one step line in the run journal, the run report, the rebuild report, the plan's files and the part's own commit.

A lock file that is only gone is no loss. A person may clean `.codelead`, or a sync or cleanup tool may remove the file. The run then writes its lock again at its next heartbeat. It says so once, in the line `The run lock was gone and is written again.` First it makes sure that git ignores the lock again, because the cleanup may have removed `.codelead/.gitignore` as well. A part's commit never holds the run lock or a stop file, whatever the ignore file says.

The run writes its lock again only when it was not silent itself. Its own timer writes a heartbeat every minute. When the file is gone and this run wrote no heartbeat for more than 75 seconds, the run stops instead. In that time another run may have taken the folder, finished, and removed its own lock. The line is `This folder's run lock is gone, and this run was silent from <TIME> to <TIME>: another run may have taken the folder meanwhile.`

For example, you press Ctrl+Z on a rebuild run in a terminal, and leave it paused. Twelve minutes later another run checks the lock, sees no heartbeat, takes the folder, finishes its work and removes its lock. Then you resume the first run. It finds no lock file, and it was silent for twelve minutes. So it stops, and it does not write its lock again.

The run counts its silence on two clocks: the computer's clock and its own process clock. The larger count wins. The process clock does not move while the machine sleeps, and the computer's clock can be set back. Either way, the silence is still counted.

> [!NOTE]
> A healthy run can be held up too. If one long step blocks the run for more than 75 seconds while someone removes its lock file, the run stops with this line. This is rare, and it is the safe side: run it again.

If another run took the folder at that very moment, its lock is there first, and that is the loss. When the lock cannot be written again, for example because its folder is gone, the run says so once and tries again at each heartbeat.

The other side can happen too. A run that was taken for ended may write its lock again while a new run takes it over. Then that run is alive after all, and the new run is refused: `This clone is in use after all: …`. Wait for that run to end, then start again.

A lock file that cannot be read is stale too. A power loss can leave it empty, full of zero bytes, or cut in the middle. The next run takes it over, and says so:

```output
Note: The clone's run lock (.codelead/run.lock) could not be read (289 bytes, every one zero; it was left by a process that ended) and is taken over.
```

A refusal names another run only when another live run holds the lock. It never names the command that was refused.

> [!NOTE]
> **For team leads:** git keeps two people's clones apart. The lock keeps two runs apart in one clone. Two clones can run two lanes of one rebuild at the same time.

## What it is not

- **Not a way around consent**. Nobody can answer a consent question during the run. `codelead rebuild run` and `codelead implement` refuse before the start when their model is remote, unless `CODELEAD_ALLOW_REMOTE_MODELS=1` is set or the configuration allows remote models with no question. The modernization program in unattended mode asks you for the consent at its start, while you are there. See [Privacy and remote models](privacy-and-remote-models.md).
- **Not a lock for reading**. The plan, the chat, [`codelead doctor`](../cli/codelead-doctor.md) and the reports never take the lock.
- **Not a lock across machines**. The run lock is in the clone. A walk database has its own lock on the machine.

## Details

- **The walk database lock**. The walk database is the database that the walks of a rebuild use. When the rebuild's run profile names it, the run also locks that database on this machine, in `~/.codelead/locks/walk-<key>.lock`. `CODELEAD_LOCKS_DIR` moves the folder. The key is a hash: no connection string is written. Two walks on one database at once would corrupt each other's evidence.
- **Who takes the lock**. `codelead rebuild run`, `codelead implement`, the modernization program, and the interactive `/modernize --transform T9 --next`, `--judge-again` and `--intervene` for the rest of their session. A session that a run drives belongs to the run and takes nothing.
- **Remote models**. `codelead rebuild run` and `codelead implement` are also refused when the configuration asks before every remote call, because nobody answers. Set `CODELEAD_ALLOW_REMOTE_MODELS=1`, or `privacy.confirmBeforeSendingRepoContextToRemote` to `false`. The modernization program in unattended mode asks the consent at its start, once for each remote provider. It does so when you start it from the chat, or from a terminal where you can type. A no ends the command before any work, with the outcome `stopped`. A consent that still comes up during the run stops the run.
- **The answer table**. One table in CodeLead decides every answer that no person typed. Each row has its reason. The session log records the table's row in the field `answerPolicy` of the event that records the answer: `user.input`, or `greenfield.auto.prompt_answered` in an automated build.
- **The terms**. A packaged release asks once for a typed `yes` to its evaluation terms. Set `CODELEAD_ACCEPT_TERMS=yes` for a scheduled job.
- **Sleep**. On macOS, a run keeps the machine awake with `caffeinate -i -s`. A Mac that sleeps makes a run very slow.
- **Evidence**. Each change of the run writes its evidence record. Each card's thread says how the card ended, with the id of its evidence record.

## Related content

- [`codelead implement`](../cli/codelead-implement.md)
- [`codelead rebuild run`](../cli/codelead-rebuild-run.md) and [`codelead rebuild`](../cli/codelead-rebuild.md)
- [`codelead modernize`](../cli/codelead-modernize.md), [`codelead modernize start`](../cli/codelead-modernize-start.md) and [`codelead modernize stop`](../cli/codelead-modernize-stop.md)
- [Prompts and recommended answers](prompts-and-recommended-answers.md)
- [Privacy and remote models](privacy-and-remote-models.md)
- [Stop and resume work](../how-to/stop-and-resume.md)
- [Work with agents](../pinboard/work-with-agents.md)
- [Run profile](../reference/run-profile.md)
- [Glossary](glossary.md)
