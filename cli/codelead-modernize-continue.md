---
title: codelead modernize continue
description: Mark the recordings of the modernization program as made, then run the next stages.
kind: reference
area: cli
date: 2026-11-20
---

# codelead modernize continue

**Applies to:** CodeLead 0.1 and later

`codelead modernize continue` tells the [modernization program](codelead-modernize.md) that the recordings are made. It marks the `recordings` stage as done, then runs the next stages, as [`codelead modernize next`](codelead-modernize-next.md) does.

## Name

`codelead modernize continue` - Marks the recordings as done, then runs the next stages.

## Synopsis

```console
codelead modernize continue [--no-install] [--answers terminal|channel]
codelead modernize continue -h|--help
```

## Description

The second stage, **Record the journeys**, is a person's work. Someone who knows the application walks its journeys while the [Analyst](../analyst/record-a-journey.md) records them. CodeLead cannot know when that work is finished, so the stage waits. Run `continue` when you have made the recordings.

`continue` counts the recordings that were drafted into journeys. When it finds none, it asks you first.

### No recording at all

The exploration that the `read` stage makes is not a recording of a person. When no person recorded a journey, `continue` does not go on by itself. It asks one question:

<!-- described, not captured -->
```output
  A journey is one thing a person does in the old application, from start to end, such as creating an order. You walk through it once, and CodeLead records each step.
  The rebuild is judged on journeys. Without yours, it is judged only on the ones CodeLead makes itself, from the code and from any screen it explored.
  To record: in the Analyst view, choose "Record a journey". Or run codelead analyst record --base http://localhost:5080/. Then choose Continue again.
No journey was recorded by a person. What should Continue do?
  1. Do not continue (recommended)
     …
  2. Go on without recordings
     …
[1-2]
```

- **Do not continue**: no stage runs. The step stays open. Record a journey, then run `continue` again.
- **Go on without recordings**: the step is done, and the next stages run. They can call models. The step then says that you chose it, and how to record later.

When nobody can answer, the step waits and prints the command of the answer. Give it, then continue:

```console
codelead modernize answer noRecordings=go-on
codelead modernize continue
```

The next `continue` takes the answer once. When a journey was recorded after your answer, the answer is not used, and `continue` says so. This is also true when you record while the question is open. CodeLead reads the folder again before it goes on.

A recording with no step does not count: nothing was recorded in it. CodeLead names its folder and ignores it. Once its recorder is closed, you can delete the folder.

To record later, look at whether the rebuild is made:

- **The rebuild is not made yet**: `codelead modernize run recordings` opens the step again.
- **The rebuild is made already**: record and draft the journey. Then run [`codelead rebuild journeys --refresh --include-recordings`](codelead-rebuild-journeys.md) in the rebuild, and `codelead rebuild journeys --prove` there.

### A recording that is not drafted

The rebuild reads a recording only through its **draft**: the file `journeys.json` beside `recording.json`. [`codelead analyst draft`](../analyst/reference/analyst-draft.md) writes it. It calls no model.

When a recording has no draft, `continue` does not pass it by. It names the recording and asks one question. For example, with three recordings and one draft:

<!-- described, not captured -->
```output
  The rebuild reads a recording only through its draft, the journeys.json beside it. It will not read these:
  Not drafted: analyst-recordings/2026-11-20T09-30-00Z
  Not drafted: analyst-recordings/2026-11-20T10-15-00Z
2 of 3 recordings are not drafted. What should Continue do?
  1. Draft them now and continue (recommended)
     …
  2. Continue without them
     …
  3. Do not continue
     …
[1-3]
```

- **Draft them now and continue**: CodeLead writes the drafts, then runs the next stages. When a draft fails, CodeLead says which recording and why, and does not continue. The other drafts stay.
- **Continue without them**: the next stages run. The rebuild does not read these recordings.
- **Do not continue**: no stage runs. The step waits. Its card names these recordings, with the time when `continue` read the folder.

A long list is cut: ten recordings are named, then a line such as `And 5 more in the folder analyst-recordings.` The step's card names them all.

A draft can also be there, and the walk's check refuses it. The question then says `Draft refused:` with the reason. CodeLead does not draft that recording again, because the result would be the same. Correct the draft until [`codelead analyst check`](../analyst/reference/analyst-check.md) finds no problem.

When nobody can answer, `continue` does not choose for you. This is so in unattended mode, and in a run with no terminal and no `--answers channel`. The step waits. It prints the recordings and the two answers that it takes. Give one, then continue:

```console
codelead modernize answer undraftedRecordings=draft
codelead modernize continue
```

`undraftedRecordings=leave-out` goes on without them. That choice is kept for these recordings until the rebuild is made.

The answer is only for the recordings that the step's card names together with the two answers. `continue` writes that card when it stops. In unattended mode, a step that you open again also writes it, when recordings are not read. Without such a card, the answer is refused, and CodeLead says to run `continue`. When the recordings in the folder change after your answer, the answer is not used. `continue` says so, and asks again or waits again.

### A recording that signs in another way

When you record, you choose how you sign in: **New users**, **Given accounts** or **Integrated**. The rebuild's journeys all sign in one way. Before the rebuild is made, the oldest recording decides which way. CodeLead's own journeys of another way are then left out. After it is made, the rebuild's way stays, and the recording is left out.

The recorder's own window uses other names for the same choices:

| On the page | In the recorder's own window |
|---|---|
| **New users** | **Its own sign-in form**. The box **I sign in with an account that exists already** is not ticked. |
| **Given accounts** | **Its own sign-in form**. The box **I sign in with an account that exists already** is ticked. |
| **Integrated** | **Windows sign-in** |

`continue` does not do this in silence. It asks one question:

<!-- described, not captured -->
```output
  The rebuild's journeys all sign in one way, and the oldest recording decides it: analyst-recordings/2026-11-20T09-30-00Z uses Integrated.
  Left out because of this: 20 journeys that CodeLead drafted from the code (New users).
  Record again and choose New users to match CodeLead's journeys. In the recorder's own window, that is "Its own sign-in form", with "I sign in with an account that exists already" not ticked. Then draft the new recording. To keep CodeLead's journeys, also move analyst-recordings/2026-11-20T09-30-00Z out of the folder analyst-recordings.
Journeys are left out, because a recording signs in another way. What should Continue do?
  1. Do not continue (recommended)
     …
  2. Continue all the same
     …
[1-2]
```

The step's card says the same before you continue. When a recording is also not drafted, the question about that recording holds these lines, and you are asked once.

When nobody can answer, the step waits. Give the answer, then continue:

```console
codelead modernize answer mixedSignIn=go-on
codelead modernize continue
```

When a recording is also not drafted, the step takes both answers. You can give them together.

**The sign-ins are compared twice.** CodeLead drafts its own journeys from the code after this step. Until then, nobody knows which choice fits them, and the card and the question say so. They do not advise a choice then:

<!-- described, not captured -->
```output
The journeys that CodeLead drafts from the code are not known yet. The sign-ins are compared again before the rebuild is made.
```

The second time is at the start of [Initialize the rebuild](codelead-rebuild-init.md), before it writes anything. It asks the same question. What you answered here counts there, when the same journeys are left out. On **Do not continue**, no rebuild is made, and that stage waits. When nobody can answer, it waits too.

That stage also looks for recordings that are not drafted. So when you record again and forget the draft, the rebuild is not made without your recording. It asks [the question about the draft](#a-recording-that-is-not-drafted). When you choose to draft, it then compares the sign-ins again. What you chose to leave out at this step is not asked about again.

The stage's card has the way **Go back to the Recordings step**. It runs `codelead modernize run recordings`. It opens that step only: the stages that are done stay done, and are not run again. There you record with the named choice, and draft. Then `continue` goes on to Initialize the rebuild.

When nobody can answer, give the answer and run the stage:

```console
codelead modernize answer mixedSignIn=go-on
codelead modernize run rebuild-init
```

CodeLead reads the folder again after your answer. When something else is left out by then, it asks again. When nothing is left out any more, it goes on.

When a file cannot be read, CodeLead cannot compare the sign-ins. It names the file and the reason, and asks whether to go on. The journeys drafted from the code are in a file that CodeLead makes. When the program is past Extract the model, the card offers **Extract the model again**: `codelead modernize run model`, with no model call. What you changed by hand in that file is lost. Before that stage, nothing is asked: the stage writes the file new later.

When a recording that fits is there already, and only an older one decides, nothing has to be recorded again. Move the older recording's folder out of `analyst-recordings`.

> [!IMPORTANT]
> For an application with Windows authentication, CodeLead does not join recordings with the journeys that it drafts from the code yet. This is so also for a recording made with Windows sign-in. It is a known limit, and CodeLead says so. You can choose one of two ways. Keep the recording, and CodeLead's drafted journeys are left out. Or move the recording's folder out of `analyst-recordings`, and they are kept. After the rebuild is made, you can continue: the recording stays out of the rebuild.

### When the step is done already

A second `continue` does not ask again. The program goes on. When you made a recording since, and it is not drafted, one line names it. What you can do depends on the rebuild:

- **The rebuild is not made yet**: open the step again, then continue. `continue` asks about the recording.

  ```console
  codelead modernize run recordings
  codelead modernize continue
  ```

- **If the rebuild already exists**, draft the recording, then run [`codelead rebuild journeys --refresh --include-recordings`](codelead-rebuild-journeys.md) in the rebuild. This adds new confirmed recordings and preserves your existing journeys. In the same rebuild folder, run `codelead rebuild journeys --prove` against a test copy of the old application before the new steps can judge the rebuild. The walk submits forms and can change data.

> [!NOTE]
> **New to this?** A recording is better evidence than code: it shows what a real person does in the application. The more journeys you record, the more the walk of the new application can check.

> [!TIP]
> **For experienced users:** `continue` is the only command that marks `recordings` as done. `next` never runs it. In the chat, the same command is `/modernize --continue`.

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 2. See [Licence and plans](../concepts/licence-and-plans.md).

## Options

- **`--no-install`**

  The rebuild's initialization does not run `npm install`.

- **`--answers terminal|channel`**

  Where the run's questions are answered. `terminal` is the default: a question is asked in the terminal, as before. It is also written to `.codelead/question.json`, and `codelead modernize answer --question <ID> <VALUE>` can answer it from elsewhere. With no terminal, a question is declined. `channel` is the same, except with no terminal: an approve-mode run then waits for that answer. Use `channel` when another process starts the run with no terminal, and answers its questions. See [The open question](../reference/modernization-state-file.md#the-open-question).

## Examples

- Continue after the recordings, on the Basic Store sample on a Mac. The `pins` stage then fails, because the sample needs Visual Studio's MSBuild:

  ```console
  codelead modernize continue --no-install
  ```

  <!-- described, not captured -->
  ```output
  Record the journeys: done (5 recordings drafted: …).
  ▸ Pin the contracts (codelead modernize run pins)
    Failed: The pins of webapp need Visual Studio's MSBuild, and it is not on this machine.
    The pins of webapp need Visual Studio's MSBuild, and it is not on this machine: webapp is a .NET Framework web project that the .NET SDK cannot build (webapp: non-SDK, v4.5, imports Microsoft.WebApplication.targets). MSBuild was not found (looked: msbuild on the PATH (Mono's; Visual Studio's MSBuild runs on Windows only): not found). No built assembly of webapp to reference in its place (looked for WebApplication1/bin/WebApplication1.dll). Nothing was asked of the model: the gate's dotnet build of the pins could only fail with MSB4019.
    The way out: Run it on Windows with Visual Studio or its Build Tools (the web development build tools workload): …; Or copy the output of a Windows build of webapp to WebApplication1/bin/: the pins then reference WebApplication1.dll in place of the project; Or declare this scope's commands in .codelead/validation.json: …
    Then: codelead modernize run pins
  ```

  See [Build .NET Framework projects on Windows](../how-to/build-on-windows.md).

- Continue on Windows, where the pins can build. The `pins` stage then calls the model, and you approve each landing:

  ```console
  codelead modernize continue
  ```

  <!-- described, not captured -->
  ```output
  Record the journeys: done (3 recordings drafted).
  ▸ Pin the contracts (codelead modernize run pins)
  …
  Apply this patch? …
  …
    Done: …
  ▸ Transform in place (codelead modernize run in-place)
  …
  ```

- Continue in the chat, in a session:

  ```console
  codelead> /modernize --continue
  ```

  <!-- described, not captured -->
  ```output
  Record the journeys: done (…).
  ▸ Pin the contracts (codelead modernize run pins)
  …
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The run ended at a stage that waits for you, or every stage is done. Also when there is no recording, or one is not drafted, and the program did not go on. |
| `1` | A stage failed. |
| `2` | The command was refused: a folder without the Pro plan, another process runs a program here, or the state file cannot be read. |

## Files

`continue` reads and writes `.codelead/modernization.json`. It reads the Analyst's recordings. When you choose to draft, it writes `journeys.json` and `journeys.md` beside each recording that has no draft. Each stage that runs writes its own files. See [`codelead modernize`](codelead-modernize.md#files).

## See also

- [`codelead modernize start`](codelead-modernize-start.md): the command before it.
- [`codelead modernize next`](codelead-modernize-next.md)
- [Record a journey](../analyst/record-a-journey.md)
- [Tutorial: record journeys with the Analyst](../tutorials/record-journeys-with-the-analyst.md)
- [Pins](../modernization/pins.md): the stage after the recordings.
