---
title: codelead modernize status
description: Print the modernization program's state, each stage's status and problem, the answers and what comes next.
kind: reference
area: cli
date: 2026-11-20
---

# codelead modernize status

**Applies to:** CodeLead 0.1 and later

`codelead modernize status` prints where the [modernization program](codelead-modernize.md) stands: each stage with its status and its problem, the answers, and the command to run next. It runs nothing.

## Name

`codelead modernize status` - Prints the state file.

## Synopsis

```console
codelead modernize status [--json] [--sign-in]
codelead modernize status -h|--help
```

## Description

The program keeps its state in `.codelead/modernization.json`. `status` reads it and prints it for people:

- one line for each stage, with its status and its times. A stage whose run waits on your answer reads `waiting for you`, with the question. See [A run that waits for you](#a-run-that-waits-for-you);
- the arrow `← the program is here` on the current stage;
- under a stage that waits or failed, its problem: what happened, the way out, and the line to run after;
- under the Model stage, an `Older reading:` line when the stored System Model is older than this CodeLead's reading. The line says to run the stage again, then [`codelead rebuild journeys --refresh`](codelead-rebuild-journeys.md) in the rebuild. See [The System Model](../modernization/system-model.md#when-codelead-reads-more-than-the-stored-model);
- the answers that the rebuild uses;
- `Next:`, the command to run now.

A stage has one of six statuses: `pending`, `running`, `waiting`, `done`, `failed` or `skipped`.

`status` also checks that a `running` stage really runs. A power loss, a restart or a killed process can stop a stage without a word. Then no live run holds the run lock, `.codelead/run.lock`. The file is not there, or it cannot be read. Or its process on this machine has ended. Or the machine restarted after its last heartbeat: the lock keeps the machine's uptime, and an uptime now lower than that is a restart. `status` then says:

- `left running by a process that ended` in place of `running`;
- one line under the stage that says what was interrupted, and where. For example: `Transform in place was interrupted on 2026-12-05 18:02Z: its process ended while it waited for your answer to 'Apply this patch?'`. The question comes from the question file that the stopped run left. Without one, the line names the transform's last step, from its last safe point;
- the reason under the stage, and the way out: `codelead modernize run <stage>` runs it again. What it finished before is kept;
- the last safe point the stage goes on from, when there is one: `Its last safe point (…): running it again asks for the checked patch of … again: no model call, …`;
- that same line as `Next:`.

`status` changes nothing. The next run of the program marks the stage `failed`, with that reason. It says the same line once (`Note: Transform in place was interrupted on …`), and keeps it on the stage until the stage runs again. A stage that a live run holds is `running`, as before. See [Stop and resume](../how-to/stop-and-resume.md#a-transform-that-a-restart-cut).

Sometimes nothing is certain. The run's process number is alive, but it gave no sign of life for 10 minutes. Or the machine's clock puts its start after the heartbeat. The run may only be paused: a laptop asleep, or a virtual machine its host paused. `status` then keeps `running`, and says only what it reads, on one line under the stage. `--json` gives the same on the stage, as `quiet` with `since` and `words`:

<!-- described, not captured -->
```output
  7. Build and verify: running (05:07Z)  ← the program is here
       No sign of life since 2026-12-13 05:40Z; the run may be paused, or it ended without closing: a start checks for about two minutes first.
```

The check lasts about a minute when the run gave no heartbeat for 10 minutes. It lasts about two minutes when only the machine's clock speaks against the run.

For **Build and verify**, the line under the stage speaks of its run. It names the run by its start, and gives its last sign of life: the run's last progress, or its lock's last heartbeat when later. It says what was kept: the parts the run accepted, and the part that was in work, which the next run takes again. Say you pressed Stop, then restarted the machine before the part in work ended. The line ends with `while it was stopping`, and the next run marks the stage stopped, as you asked. `--json` gives the same line in the stage's `interrupted.words`. See [You pressed Stop and restarted the machine](codelead-modernize-stop.md#you-pressed-stop-and-restarted-the-machine).

### A run that waits for you

A running stage can stop and wait for an answer, for example on `Apply this patch? [Y/n]`. The question is then in `.codelead/question.json`. `status` says:

- `waiting for you` in place of `running`;
- under the stage, the question, what it is about, its answers with the recommended one, and the time it was asked;
- the line that answers it: `codelead modernize answer --question <ID> <VALUE>`. When the run reads a terminal, a line typed there answers it too;
- that same line as `Next:`.

A question whose process on this machine has ended is not shown. Nobody waits for its answer, and the stage reads `left running by a process that ended`. See [The open question](../reference/modernization-state-file.md#the-open-question).

### Who runs

While a run holds the folder, `--json` has `run` at the top level:

```json
"run": { "pid": 4242, "host": "my-machine", "since": "2026-12-30T22:39:38.000Z", "command": "codelead modernize continue", "answers": "page", "outputLost": true }
```

| Key | What it says |
|---|---|
| `pid`, `host` | The process, and its machine. |
| `since` | When the run took the folder. |
| `command` | The run's command. |
| `answers` | How its questions are answered: `page`, `channel` or `terminal`. Absent for a run that is not a command of the program. |
| `outputLost` | `true` when nobody reads the run's output any more, for example after the window closed. CodeLead learns this when the run prints its next line. A run that only waits does not know it yet. Absent otherwise. |

With `outputLost`, `status` without `--json` says: `This run's window is gone. It goes on; stop it with codelead modernize stop.`

### Words from an earlier CodeLead

A stage that waits or failed keeps the words of the CodeLead that wrote them. After you update CodeLead, those words can be old: they can ask for a file that the new CodeLead writes by itself. Each problem keeps the build that wrote it (`problem.by`). When it is not the installed build, `status` says one line under the problem:

<!-- described, not captured -->
```output
  5. Extract the model: waiting (18:53Z–18:54Z)  ← the program is here
       The extraction gate needs your reasons: the gate still holds 36 findings of the ASP.NET Identity scaffold.
       The way out: Write docs/codelead/rebuild/extraction-dispositions.json by hand. Then: codelead modernize next
       These words are from an earlier CodeLead: run the stage again to see what it needs now (codelead modernize run model).
```

A problem without `by` was written before CodeLead kept it, so it counts as earlier too. CodeLead reads its own `BUILD` stamp for this, and runs no git command. When the installed build is not known, `status` compares nothing. A run that stops at such a stage, such as `codelead modernize next`, says the same line.

> [!NOTE]
> **New to this?** Run `status` whenever you come back to a modernization. The `Next:` line says what to do.

> [!TIP]
> **For experienced users:** `--json` prints the state file as it is: `schema`, `application`, `mode`, `answers`, `current`, and `stages`. Each stage has `id`, `title`, `status`, `command`, `chat`, `startedAt`, `finishedAt`, `outputs`, `evidence` and `problem`. A `running` stage that no process runs also has `"abandoned": true`, after its other fields; its `command` runs it again. After it comes `interrupted`: `at`, `words` (the one line), `question`, and the last safe point's `step` and `command`. A failed stage that the next run marked keeps `interrupted` in the file. A stage that goes on from a safe point also has `safePoint`: `command`, `step`, `at`, `checkedAt`, `reusable` and `goesOn`. While a live run waits on a question, the JSON ends with `openQuestion`. It is the whole question, as `.codelead/question.json` holds it: its `id`, `stage`, `question`, `about`, `answers`, `recommended` and more. A stop can damage the state file. Then CodeLead reads its last good copy, and the JSON ends with `rebuilt`. See [A file that a stop damaged](../reference/modernization-state-file.md#a-file-that-a-stop-damaged). A stage that waits or failed, whose problem an earlier CodeLead wrote, also has `"problemFrom": "earlier"`, last. The JSON always ends with `codelead`: the installed CodeLead, `{ "version": "0.1.0", "build": "0.1.0+5285223a 2026-12-10T01:00:00.000Z" }`. `build` is there only when CodeLead knows it. Nothing else differs from the file. The [Modernize wizard](../extension/modernize-wizard.md) reads the same file. See [Modernization state file](../reference/modernization-state-file.md).

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 2. See [Licence and plans](../concepts/licence-and-plans.md).

## Options

- **`--json`**

  Prints the state file as it is. The default is the summary in words. With no program in the folder, it prints what the installed CodeLead can do. See the last example.

- **`--sign-in`**

  With `--json`: also compares how the recordings and the journeys sign in now, whatever the state of the Recordings step. The stage `recordings` then has [`signIn`](../reference/modernization-state-file.md#the-problem) as the folder is now. Without this option, `signIn` is read now only while a stage waits on the recordings. Otherwise it is what `continue` stored. The option writes nothing, and changes nothing in the summary in words.

## Examples

- See where the program stands, while it waits for the recordings:

  ```console
  codelead modernize status
  ```

  ```output
  The modernization program of webapp (aspnet-mvc), approve mode; updated 2026-11-20T04:20:59.164Z.
    1. Read the application: done (04:20Z–04:20Z)
    2. Record the journeys: waiting (04:20Z–04:20Z)  ← the program is here
         Record the journeys: The Analyst's recordings are a person's: someone who knows the application walks its journeys while the Analyst records them. No journey is recorded yet. Continue asks before it goes on without any.
         The way out: Record each journey with the Analyst view's "Record a journey", or run codelead analyst record --base <the application's address>; then continue. Then: codelead modernize continue
    3. Pin the contracts: pending
    4. Transform in place: pending
    5. Extract the model: pending
    6. Initialize the rebuild: pending
    7. Build and verify: pending
    8. Write the audit pack: pending
  Answers: rebuildFolder=../store-modernize-rebuild, template=dotnet-next-shadcn, framework=(none), identity=(none), database=(none).
  Next: codelead modernize continue
  ```

- See a failed stage and its way out:

  ```console
  codelead modernize status
  ```

  ```output
  The modernization program of webapp (aspnet-mvc), approve mode; updated 2026-11-20T04:21:52.264Z.
    1. Read the application: done (04:20Z–04:20Z)
    2. Record the journeys: done (04:20Z–04:21Z)
    3. Pin the contracts: failed (04:21Z–04:21Z)  ← the program is here
         The pins of webapp need Visual Studio's MSBuild, and it is not on this machine: …
         The way out: Run it on Windows with Visual Studio or its Build Tools (the web development build tools workload): …
    4. Transform in place: pending
    5. Extract the model: done (04:21Z–04:21Z)
    6. Initialize the rebuild: pending
    7. Build and verify: pending
    8. Write the audit pack: pending
  Answers: rebuildFolder=../store-modernize-rebuild, template=dotnet-next-shadcn, framework=(none), identity=keep, database=sample-seed.
  Next: codelead modernize run pins
  ```

  The `model` stage is done here because it was run by hand with [`codelead modernize run model`](codelead-modernize-run.md).

- See a stage that a power loss stopped. The run lock was left full of zero bytes:

  ```console
  codelead modernize status
  ```

  ```output
  The modernization program of webapp (aspnet-mvc), approve mode; updated 2026-12-05T18:00:00.000Z.
    1. Read the application: done (18:00Z–18:00Z)
    2. Record the journeys: done (18:00Z–18:00Z)
    3. Pin the contracts: done (18:00Z–18:00Z)
    4. Transform in place: left running by a process that ended (18:00Z)  ← the program is here
         Transform in place was interrupted on 2026-12-05 18:02Z: its process ended while it waited for your answer to 'Apply this patch?'.
         Transform in place: did not finish: the process that ran it ended before the stage finished (its run lock .codelead/run.lock could not be read: 289 bytes, every one zero).
         The way out: Run the stage again; what it finished before is kept. Then: codelead modernize run in-place
         Its last safe point (/modernize --transform T1 --scope Store.Data --target net10.0): running it again asks for the checked patch of 2026-12-05 18:01Z again: no model call, once the files it touches are checked.
    5. Extract the model: pending
    6. Initialize the rebuild: pending
    7. Build and verify: pending
    8. Write the audit pack: pending
  Answers: rebuildFolder=../store-modernize-rebuild, template=dotnet-next-shadcn, framework=(none), identity=(none), database=(none).
  Next: codelead modernize run in-place
  ```

  The run takes over the lock that cannot be read, and says so: `Note: The clone's run lock (.codelead/run.lock) could not be read (289 bytes, every one zero; it was left by a process that ended) and is taken over.`

- See **Build and verify** after you pressed Stop and restarted the machine:

  ```console
  codelead modernize status
  ```

  <!-- described, not captured -->
  ```output
  …
    7. Build and verify: left running by a process that ended (05:07Z)  ← the program is here
         Build and verify was interrupted: the run of 2026-12-13 05:07Z ended without closing (last sign of life 2026-12-13 05:40Z), while it was stopping. Kept: the 2 parts it accepted; the part in flight (Products: details screen) was not finished, and the next run takes it again.
         Build and verify: stopped: stopped by the person; then the run of 2026-12-13 05:07Z ended without closing (last sign of life 2026-12-13 05:40Z).
         The way out: Run the stage again when you are ready; what it finished before the stop is kept. Then: codelead modernize run rebuild
  …
  Next: codelead modernize run rebuild
  ```

- See a stage that waits for your answer before a landing:

  ```console
  codelead modernize status
  ```

  <!-- described, not captured -->
  ```output
  The modernization program of webapp (aspnet-mvc), approve mode; updated 2026-12-07T00:39:41.000Z.
    1. Read the application: done (00:20Z–00:21Z)
    2. Record the journeys: done (00:21Z–00:30Z)
    3. Pin the contracts: done (00:30Z–00:35Z)
    4. Transform in place: waiting for you (00:36Z)  ← the program is here
         The run asks: Apply this patch?
           Files: webapp/Web.config (modified), webapp/Global.asax.cs (modified)
           The patch check passed with 1 note. CodeLead recommends applying.
         Answers: y (Yes, recommended), n (No) (the patch check passed; 1 note to read). Asked at 00:39Z.
         To answer: codelead modernize answer --question q-20261207T003941Z-4f2a9c y|n (or type it in the run's terminal)
    5. Extract the model: pending
    6. Initialize the rebuild: pending
    7. Build and verify: pending
    8. Write the audit pack: pending
  Answers: rebuildFolder=../store-modernize-rebuild, template=dotnet-next-shadcn, framework=(none), identity=keep, database=sample-seed.
  Next: codelead modernize answer --question q-20261207T003941Z-4f2a9c y|n
  ```

- Read the state file as JSON:

  ```console
  codelead modernize status --json
  ```

  ```output
  {
    "schema": "codelead.modernization/1",
    "application": {
      "root": ".",
      "webProject": "webapp",
      "kind": "aspnet-mvc",
      "baseUrl": null
    },
    "mode": "approve",
    "answers": {
      "rebuildFolder": "../store-api",
      "template": "dotnet-next-shadcn",
      "framework": "net8.0",
      "identity": "keep",
      "database": "sample-seed"
    },
    "current": "pins",
    "stages": [
      {
        "id": "read",
        "title": "Read the application",
        "status": "done",
        "command": "codelead modernize run read",
        "chat": "/modernize --run read",
  …
  ```

- Run it in a folder with no program:

  ```console
  codelead modernize status
  ```

  ```output
  No modernization program has been started in this folder yet (.codelead/modernization.json is not here). Steps typed by hand with /modernize do not start it. Start it with codelead modernize start [--base <url>] [--unattended]: it reads the application again, and the recordings and pins already in the folder stay and are used.
  ```

  With `--json`, a page or a script gets the same words, and what the installed CodeLead can do. There are no stages. The exit code is still 1, and the words also go to standard error:

  <!-- described, not captured -->
  ```json
  {
    "started": false,
    "words": "No modernization program has been started in this folder yet …",
    "codelead": {
      "version": "0.1.0",
      "features": ["answers-page", "run-go-on", "rebuild-progress", "run-limits", "stronger-model", "source-profile", "status-sign-in"]
    }
  }
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The state was printed. |
| `1` | There is no program in this folder. |
| `2` | The state file cannot be read, or the folder does not have the Pro plan. |

## Files

`status` reads `.codelead/modernization.json` and `.codelead/run.lock`. It reads `.codelead/question.json` when a run waits on a question. While the recordings wait, it reads `analyst-recordings/`. It writes nothing.

## See also

- [`codelead modernize`](codelead-modernize.md)
- [Modernization state file](../reference/modernization-state-file.md)
- [The Modernize wizard](../extension/modernize-wizard.md): the same state, as a page.
- [`codelead modernize run`](codelead-modernize-run.md): run the stage that `Next:` names.
- [Results and stops](../concepts/results-and-stops.md)


## Finished stages

Every done stage carries a **Run this stage again** way in `status --json`. Its `does`, `leaves` and `loses` come from that stage; `confirm` asks the page to show those consequences before running it. The way runs only that stage. The pins row also carries **Bring the narration up to date** when project units need reading. This applies even if pins is already done.

A stage records the build that made its completed output in `outputBy`. When the known builds differ, status names both: **Made by CodeLead <stamp>; this CodeLead is <stamp>**. With no saved stamp it says **Made before CodeLead recorded which build made it**. These are facts, not instructions to rerun. The JSON marks these outputs with `outputFrom: "earlier"` and supplies the line in `outputWords`. This does not predict what a rerun would change. `summary` is the last run's end line, including its output comparison when a completed stage ran again. Status adds these ways and older-output words without rewriting the state file.
