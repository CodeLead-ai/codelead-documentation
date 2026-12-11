---
title: codelead modernize reopen
description: Reopen one part of the rebuild's plan with your reason, so that Build and verify composes it again, from the wizard's card or a terminal.
kind: reference
area: cli
date: 2026-12-10
---

# codelead modernize reopen

**Applies to:** CodeLead 0.1 and later

`codelead modernize reopen` plans one part of the rebuild again, with your reason. Use it for a part that a rebuild run parked, or for a part that holds work you want composed again. It calls no model, and it changes no file of the rebuild's code. The next run of [Build and verify](../modernization/rebuild.md) composes the part again at its turn.

## Name

`codelead modernize reopen` - Plans one part of the rebuild again, with your reason.

## Synopsis

```console
codelead modernize reopen <PART> --reason <WHY>...
codelead modernize reopen -h|--help
```

## Description

A rebuild run parks a part after its attempts did not land. For example, the patch check refused the same change twice. A part like that waits for a person: something must change first, such as a rule of the gate or what the part asks. When it has changed, you reopen the part.

In the [Modernize wizard](../extension/modernize-wizard.md#5-rebuild), the card of **Build and verify** has a button for each part that waits on you, such as **Reopen shell:menu**. The button asks for your reason in a text field, then runs this command. You never need the chat for it.

What `reopen` writes:

- **An evidence record** in the rebuild, with the command `reopen`, the part, your reason, and the attempts that had parked it. From that record on, the plan counts the part's attempts again from zero. See [Evidence record format](../reference/evidence-record-format.md).
- **The plan's files and the rebuild report**, written again, when no run goes on.
- **The stage's card** in `.codelead/modernization.json`: the part no longer waits on you.

It is the same as the chat's `/modernize --transform T9 --reopen <PART> --reason <WHY>` in the rebuild. See [`/modernize`](../chat-commands/modernize.md).

> [!NOTE]
> **New to this?** A part is one piece of the rebuild's plan: an endpoint, a screen, the menu, the data access. Reopening a part does not undo anything. What the part built so far stays, and its next composition changes it in place.

### While Build and verify runs

The page can run this command while a run goes on. Then CodeLead writes only the evidence record. The run reads it when it takes its next part, and plans the part again. The part in work is refused, with when you can reopen it:

```output
Refused: shell:menu is in work now (since 19:42Z): it is reopened once its session ends, when the card shows another part in work or the run has ended. Nothing was written.
```

### What CodeLead refuses

`reopen` refuses, writes nothing, and exits with code 2 in these cases:

| The case | The words |
|---|---|
| No reason | `Refused: reopening shell:menu needs a reason: --reason <why> (its evidence record says why the part is planned again). Nothing was written.` |
| A part that the plan does not hold | `Refused: the rebuild's plan has no part shell:sidebar: there is nothing to reopen. Nothing was written.` |
| A part that is planned already | `Refused: shell:menu is planned already (…): the next run of Build and verify composes it, so there is nothing to reopen. Nothing was written.` |
| A part that the plan drops | `Refused: home.legacy:screen is dropped (…): the plan rebuilds nothing of it, so there is nothing to reopen. Nothing was written.` |
| The part in work | See [While Build and verify runs](#while-build-and-verify-runs). |
| No program, or no rebuild folder | `Refused: there is no modernization program here (.codelead/modernization.json): no rebuild to reopen a part of. Nothing was written.` |

Without the `--reason` option, the command line itself is refused, also with exit code 2.

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 2. See [Licence and plans](../concepts/licence-and-plans.md).

## Arguments

- **`<PART>`**

  The part's id, as the rebuild's plan and the stage's card name it. For example: `shell:menu`, `home.about:endpoint`, `data-access`.

## Options

- **`--reason <WHY>...`**

  Why the part is planned again. It is required. The words after it are joined with spaces, so quotes are not needed. Use quotes when the reason holds a character that your shell reads, such as `;`.

- **`-h|--help`**

  Prints the command's help.

## Examples

- Reopen a part that the run parked, once the rule its gate needed is built. Run it in the old application's folder:

  ```console
  codelead modernize reopen shell:menu --reason the patch check now takes the menu's file
  ```

  <!-- described, not captured -->
  ```output
  Reopened shell:menu (the shell's menu: the menu of the shell Views/Shared/_Layout.cshtml): it was parked after 2 attempts that did not land. Reason: the patch check now takes the menu's file
  Evidence record (reopened): ../store-rebuild/.codelead/knowledge/evidence/ev-20261210194500-a1b2c3.json. Nothing in the rebuild's code was changed.
  Now: planned (no evidence record shows it landed). Then: codelead modernize run rebuild composes it at its turn.
  ```

- Reopen a part without a reason. CodeLead refuses, and the exit code is 2:

  ```console
  codelead modernize reopen shell:menu --reason ""
  ```

  ```output
  Refused: reopening shell:menu needs a reason: --reason <why> (its evidence record says why the part is planned again). Nothing was written.
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The part was reopened. |
| `2` | The command was refused, and nothing was written: no reason, a part that has nothing to reopen, the part in work, no program or no rebuild, a state file that cannot be read, or a folder without the Pro plan. |

## Files

| File | What `reopen` does with it |
|---|---|
| `<rebuild>/.codelead/knowledge/evidence/` | Adds the reopen record. |
| `<rebuild>/docs/codelead/rebuild/rebuild-plan.json` and `rebuild-plan.md` | Writes them again with the part planned, when no run goes on. |
| `<rebuild>/.codelead/rebuild-report.html` | Writes it again, when no run goes on. |
| `.codelead/modernization.json` | Takes the part out of what the Build and verify card says waits on you. See [Modernization state file](../reference/modernization-state-file.md#a-rebuild-runs-progress). |

## See also

- [`codelead modernize`](codelead-modernize.md)
- [The rebuild](../modernization/rebuild.md)
- [The Modernize wizard](../extension/modernize-wizard.md#5-rebuild)
- [`codelead rebuild run`](codelead-rebuild-run.md)
