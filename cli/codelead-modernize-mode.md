---
title: codelead modernize mode
description: Change the mode of the modernization program after it started - approve or unattended - with nothing else changed.
kind: reference
area: cli
date: 2026-12-09
---

# codelead modernize mode

**Applies to:** CodeLead 0.1 and later

`codelead modernize mode` changes the mode of the [modernization program](../modernization/the-program.md) after it started. It changes the mode in the state file, `.codelead/modernization.json`, and nothing else. No stage runs, no answer is recorded, and no file of the application changes.

## Name

`codelead modernize mode` - Changes the program's mode between runs.

## Synopsis

```console
codelead modernize mode approve|unattended
codelead modernize mode -h|--help
```

## Description

The mode is chosen at the start, with [`codelead modernize start`](codelead-modernize-start.md) and `--unattended`. Sometimes it must change later. For example, an unattended run stopped because a stage needs your word, such as the reasons of the extraction gate. The stage's card then has a button for it. The button changes the mode to approve, then runs the stage again. The stage then asks you on the page.

| Mode | What happens from the next stage on |
|---|---|
| `approve` | Each landing waits for your yes, and each question is asked of you. |
| `unattended` | CodeLead gives each question its recommended answer, and stops with the reason where a step is hard to undo or nothing is recommended. |

The mode is read when a stage starts. So it changes between runs, never while a stage runs.

## Examples

```console
codelead modernize mode approve
```

```output
The program is in approve mode now (it was unattended): from the next stage on, each landing waits for your yes, and each question is asked of you.
Then: codelead modernize run model (Extract the model waits).
```

The same mode again changes nothing:

```output
The program is in approve mode already: each landing waits for your yes, and each question is asked of you. Nothing was changed.
```

## What CodeLead refuses

`mode` refuses, changes nothing and exits with code 2, in these cases:

| The case | The words |
|---|---|
| a word that is no mode | `Refused: <word> is not a mode of the program: approve (…) or unattended (…). Nothing was changed.` |
| a stage running | `Refused: <stage> is running: the mode is read when a stage starts, so it changes between runs. Wait for the run to end (or stop it: codelead modernize stop), then change it. Nothing was changed.` |
| no program here | `Refused: there is no modernization program here (.codelead/modernization.json): no mode to change.` |

> [!NOTE]
> **New to this?** The [Modernize wizard](../extension/modernize-wizard.md) runs this command for you, from a card that needs your answer in approve mode.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | The mode is changed, or it was that mode already. |
| 2 | Refused. Nothing was changed. |

## See also

- [`codelead modernize`](codelead-modernize.md)
- [`codelead modernize start`](codelead-modernize-start.md)
- [Approve mode and unattended mode](../modernization/the-program.md#approve-mode-and-unattended-mode)
- [The Modernize wizard](../extension/modernize-wizard.md)
