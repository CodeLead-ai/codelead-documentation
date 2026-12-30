---
title: codelead modernize run
description: Run one stage of the modernization program, or run it again.
kind: reference
area: cli
date: 2026-11-20
---

# codelead modernize run

**Applies to:** CodeLead 0.1 and later

`codelead modernize run <stage>` runs one stage of the [modernization program](codelead-modernize.md), and only that stage. Use it to run a stage again after you fixed the cause of its failure.

## Name

`codelead modernize run` - Runs one stage, again if it ran before.

## Synopsis

```console
codelead modernize run <STAGE> [--no-install] [--go-on] [--answers terminal|channel|page]
codelead modernize run -h|--help
```

## Description

Each stage's problem ends with the line to run after the fix, for example `Then: codelead modernize run pins`. That line is this command.

`run` runs the stage that you name, whatever its status: pending, waiting, failed or done. With `--go-on`, a stage that ends **done** is followed by the next stages, with their usual checks and questions, until one waits or fails. Without the flag it does not run the stages after it. Run [`codelead modernize next`](codelead-modernize-next.md) for those.

> [!NOTE]
> **New to this?** A stage that ran before is run again from its start. The files that it wrote before are written again. The Pin stage is different: the pins that landed stay, and it pins the facts that remain. Over an applied increment that its gate refused, it runs that gate first and composes nothing again.

> [!TIP]
> **For experienced users:** the chat runs the same stage with `/modernize --run <stage>`. See [`/modernize`](../chat-commands/modernize.md).

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 2. See [Licence and plans](../concepts/licence-and-plans.md).

## Arguments

- **`<STAGE>`**

  The stage's id: `read`, `recordings`, `pins`, `in-place`, `model`, `rebuild-init`, `rebuild` or `audit`. See [The eight stages](../modernization/the-eight-stages.md).

In approve mode, the first Build and verify asks one question, **Start Build and verify now?**. The rebuild's ground is checked before it: its sample database, blocked parts and reset. Then the dependency list's approval, when the rebuild requires one. See [The rebuild's own ground](../extension/modernize-wizard.md#the-rebuilds-own-ground). The question then says how many parts are left, and names the first ones. The run can take a long time and may call paid models when a remote role is configured. **Start it now** is recommended. **Not now: stop here** keeps the plan and completed work and leaves the stage waiting; `codelead modernize run rebuild --go-on` brings the question back. With no terminal and no channel in approve mode, the build waits for go-ahead and does not start. The waiting card's **Start Build and verify** records `rebuildStart=yes` and runs the stage; that run takes the answer once and does not ask again. Unattended runs and resumes of a rebuild already started do not ask it.

## Running a finished stage again

Updating CodeLead does not require rerunning finished stages. Status names the build that made their output and the installed build, when known. If no stamp was saved, it says so. These facts do not predict a change or ask you to spend model calls; the rerun remains your choice.

A finished stage can run again without advancing the program. Its new end line compares its output with the previous output. Extract the model reports features read for the first time, features whose kind, endpoint or screen changed, and features gone. If the narration misses project units, it says **Then: bring the narration up to date**. Other stages say whether their output changed.

Without `--go-on`, a finished stage's rerun preserves every other stage's saved state, including its problem, progress and ways. The program returns to its previous position. A failed rerun still records its own failure.

## Options

- **`--go-on`**

  After the named stage ends done, continue the program. Failed, waiting or skipped stops this command. For example, `codelead modernize run model --go-on` retries the model and then goes on to initialize the rebuild.

- **`--narration-only`**

  With `pins`, runs only the incremental narration of missing project units (`--keep-failed`), says its plan and end line, then ends without making pins. Existing narration and established facts are kept; known failures on the same source and model are not read again. The pins stage keeps its previous state. Cannot be combined with `--go-on` or another stage.

- **`--no-install`**

  The rebuild's initialization does not run `npm install`. It applies to the `rebuild-init` stage.

- **`--answers terminal|channel|page`**

  Where the run's questions are answered. `terminal` is the default: a question is asked in the terminal, as before. It is also written to `.codelead/question.json`, and `codelead modernize answer --question <ID> <VALUE>` can answer it from elsewhere. With no terminal, a question is declined. `channel` is the same, except with no terminal: an approve-mode run then waits for that answer. Use `page` for a wizard run: only the page answers, even if a terminal is attached. It reads no typed input and prints no prompt or options. The output says `Asked on the wizard's page: <question>` and `Answered on the page: <answer label>`. It omits closing `Next:` and `Then:` command instructions. In unattended mode, `page` declines a stage question instead of waiting for an answer. `channel` keeps the older behavior. See [The open question](../reference/modernization-state-file.md#the-open-question).

## Examples

- Run the `model` stage by hand. When every finding of the gate is an ASP.NET Identity page that nothing reaches, the stage records the reasons and reads the model again:

  ```console
  codelead modernize run model
  ```

  ```output
  ▸ Extract the model (codelead modernize run model)
  System Model of webapp (store-modernize/WebApplication1, inventory: project-file): 289 nodes, 184 edges; 63 entry points, 154 caller records; 5 not resolved, 0 leading nowhere.
  …
  Gate: not passed: 36 findings to resolve (36 unexplained-orphan).
  …
  The extraction gate: 36 findings, every one the ASP.NET Identity scaffold that nothing live reaches (Account/ConfirmEmail, Account/ForgotPassword, …
  …
  Gate: passed.
  …
  Rebuild map: webapp
  63 features — 22 screens, 0 fragments, 16 commands, 5 content screens, 20 authentication actions; 0 views carry jQuery; 0 facts (0 pinned), 0 anchored tests.
  …
    Done: The System Model of webapp: the gate passed (36 Identity scaffold findings recorded as intended); the feature map written.
  ```

- Run the `pins` stage again after a fix. Here the fix is not made yet, so the stage fails again with the same way out:

  ```console
  codelead modernize run pins
  ```

  ```output
  ▸ Pin the contracts (codelead modernize run pins)
    Failed: The pins of webapp need Visual Studio's MSBuild, and it is not on this machine.
  …
    Then: codelead modernize run pins
  ```

- Name a stage that does not exist:

  ```console
  codelead modernize run nothing
  ```

  ```output
  Refused: nothing is not a stage of the program: read, recordings, pins, in-place, model, rebuild-init, rebuild, audit.
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The stage is done, or it waits for a person. |
| `1` | The stage failed. |
| `2` | The command was refused: a folder without the Pro plan, an unknown stage, a program that runs in another process, a state file that cannot be read. |

## Files

`run` reads and writes `.codelead/modernization.json`, and the stage writes its own files. See [`codelead modernize`](codelead-modernize.md#files).

## See also

- [`codelead modernize`](codelead-modernize.md)
- [`codelead modernize status`](codelead-modernize-status.md): read the stage's problem.
- [`codelead modernize next`](codelead-modernize-next.md): run the stages after it.
- [The eight stages](../modernization/the-eight-stages.md)
- [Fix a stop](../how-to/fix-a-stop.md)
