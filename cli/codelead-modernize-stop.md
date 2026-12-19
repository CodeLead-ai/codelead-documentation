---
title: codelead modernize stop
description: Stop the modernization program; the running stage ends failed and no further stage runs.
kind: reference
area: cli
date: 2026-11-20
---

# codelead modernize stop

**Applies to:** CodeLead 0.1 and later

`codelead modernize stop` stops the [modernization program](codelead-modernize.md). The stage that is running ends as failed, "stopped by the person", and no further stage runs.

## Name

`codelead modernize stop` - Stops the program.

## Synopsis

```console
codelead modernize stop
codelead modernize stop -h|--help
```

## Description

Run `stop` from a second terminal, while `start`, `next`, `run` or `continue` runs in the first one. `stop` writes the program's stop file, `.codelead/modernization.stop`. The running program reads it and stops:

- The stage that is running ends **failed**, with the reason "stopped by the person".
- No further stage runs.
- A rebuild run stops after its model call in flight, inside the part that is running too. Its own stop file, `.codelead/STOP` in the rebuild, is written for that. No further paid call starts: no repair round, no try on the stronger model, no turn of an intervention. What the last call made is still checked: its build, its tests, its walk. That can take minutes, and the rebuild folder still changes meanwhile. So **Build and verify** is not marked stopped at once: it stays `running`, and its progress says `stopping: true` until the run ends it. The line says: `Stopping: Build and verify finishes the model call in flight and checks what it made, then ends (stopped by the person); no further paid call, part or stage is started. Until then its progress says stopping.` See [What a part stopped inside looks like](codelead-rebuild-run.md#what-a-part-stopped-inside-looks-like).
- When CodeLead started the old application for the stage, the run that started it stops it.
- Once the run has ended, its process ends too. A program that a gate started can leave a child that keeps the process's pipes open, as a build's worker does. So a few seconds after the run's last write, the process ends anyway, when nothing of CodeLead's is still in flight. One line on standard error says what held it.

Nothing else is stopped. `stop` never kills a process that CodeLead did not start.

Sometimes the state file says a stage is running, but its process has ended. The machine restarted, the power went out, or the process was killed. [`codelead modernize status`](codelead-modernize-status.md) shows such a stage as `left running by a process that ended`. There is nothing to stop then. `stop` marks the stage **failed**, writes no stop file, and says the way on:

```text
Nothing is running: Transform in place was left running by a process that ended (no run holds its run lock: .codelead/run.lock is not there). It is marked failed; no stop file is written.
  The way on: codelead modernize run in-place runs it again (what it finished before is kept), or codelead modernize skip in-place --reason <why> goes past it.
```

### You pressed Stop and restarted the machine

Say you pressed Stop during **Build and verify**, then restarted the machine before the part in work ended. The run's process ended with the machine. Its run locks, both stop files and its summary stay as they were. You do not delete anything by hand.

No process outlives a restart. The run lock keeps the machine's uptime with each heartbeat, and the uptime starts again from zero at a restart. So [`codelead modernize status`](codelead-modernize-status.md) knows for certain that the run ended. It says so at once, with its last sign of life and what was kept:

<!-- described, not captured -->
```text
Build and verify was interrupted: the run of 2026-12-13 05:07Z ended without closing (last sign of life 2026-12-13 05:40Z), while it was stopping. Kept: the 2 parts it accepted; the part in flight (Products: details screen) was not finished, and the next run takes it again.
```

The next run of the program puts the rest right:

- It takes over both run locks: the one in the old application's folder and the one in the rebuild.
- It marks the stage **failed**, "stopped by the person", as you asked. The reason also says how its run ended.
- It takes away both stop files. Each is said in one line, such as `Note: A stop file left by an earlier run was taken away: that run ended without closing (its last sign of life: 2026-12-13 05:40Z).`
- It closes the run's summary that still reads `running`, with the reason `process-ended`.

The parts that run accepted stay accepted. When Build and verify runs again, it takes the part that was in work again. With `codelead modernize run rebuild`, that is the same run.

### A run that may only be paused

Sometimes nothing is certain. The run lock was written by an earlier CodeLead, which kept no uptime. Or the run gave no sign of life for a while, but its process number is still alive. A laptop asleep, or a virtual machine its host paused, looks the same. Then `stop` writes the stop file as usual, and does not mark the stage failed:

<!-- described, not captured -->
```text
Stopping: the run of Build and verify gave no sign of life since 2026-12-13 05:40Z: it may be paused, or it ended without closing.
  A paused run stops after its model call in flight when it resumes. If it ended, the next start finds that out within about two minutes, and takes the stop file away.
```

The next start watches the run lock for one or two minutes. A paused run writes its heartbeat in that time: the start is refused, and the run stops on the file when it goes on. A run that stays silent is taken for ended: the start goes on as above. If that run was only stopped and goes on later, it finds its lock taken and stops at once. See [When a run finds its lock was taken](../concepts/unattended-runs.md#when-a-run-finds-its-lock-was-taken).

> [!NOTE]
> **New to this?** A stopped stage is marked failed so that the program does not run it again by itself. Run it again with [`codelead modernize run`](codelead-modernize-run.md) when you are ready.

> [!TIP]
> **For experienced users:** a stop file is an order to a run that is alive. When the run it was for has ended first, the next run removes it, with a note. A stop file written while a run is alive keeps its meaning. In the chat, stop a program with the Stop button.

This command is free: it needs no licence. A person can always stop what runs on the machine. See [Licence and plans](../concepts/licence-and-plans.md).

## Examples

- Stop a program while a stage runs. In the first terminal:

  ```console
  codelead modernize next
  ```

  In a second terminal:

  ```console
  codelead modernize stop
  ```

  <!-- described, not captured -->
  ```output
  Stopped: Read the application ends failed (stopped by the person); the step in flight finishes first, and no further stage is run.
  ```

  During the `rebuild` stage, one more line says that the rebuild run's stop file is written: `The rebuild run's stop file is written (<FOLDER>/.codelead/STOP): it stops after the model call in flight, and no further paid call starts.`

  The first terminal then shows:

  <!-- described, not captured -->
  ```output
  Stopped by the person: no further stage is run.
  ```

- Run `stop` when nothing runs:

  ```console
  codelead modernize stop
  ```

  ```output
  Nothing is running: no stage to stop.
  ```

- See the stopped stage in the status:

  ```console
  codelead modernize status
  ```

  <!-- described, not captured -->
  ```output
  …
    1. Read the application: failed (…)  ← the program is here
         … stopped by the person …
  …
  Next: codelead modernize run read
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The stop was asked, or nothing was running. |
| `2` | The command was refused: the state file cannot be read. |

## Files

| File | What `stop` does with it |
|---|---|
| `.codelead/modernization.stop` | Writes it. The running program reads it and removes it. When that run ended first, the next run removes it, with a note. |
| `.codelead/STOP` in the rebuild | Written when the `rebuild` stage runs, so that the rebuild run stops after its model call in flight. When that run ended first, the next run removes it, with a note. That is also so when the window was closed by mistake and the run's process ended later, without closing. |
| `.codelead/modernization.json` | The running program marks the stopped stage failed. |

## See also

- [`codelead modernize`](codelead-modernize.md)
- [`codelead modernize run`](codelead-modernize-run.md): run the stopped stage again.
- [`codelead rebuild run`](codelead-rebuild-run.md): its own stop file.
- [Stop and resume work](../how-to/stop-and-resume.md)
