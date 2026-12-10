---
title: codelead modernize waive
description: Waive one security finding of the modernization program with your reason, so that the Transform in place stage never changes it and the audit pack says why.
kind: reference
area: cli
date: 2026-12-09
---

# codelead modernize waive

**Applies to:** CodeLead 0.1 and later

`codelead modernize waive` waives one security finding with your reason. A waiver means: this finding stays as it is, on purpose. The [Transform in place](../modernization/transforms.md) stage never changes a waived finding, and the [audit pack](../modernization/audit-pack.md) lists it as waived, with your reason. The command runs no stage.

## Name

`codelead modernize waive` - Waives one security finding, with your reason.

## Synopsis

```console
codelead modernize waive <FINDING> --reason <WHY>...
codelead modernize waive -h|--help
```

## Description

Some security findings change who may do what when they are fixed. For example, `Delete accepts a write without [Authorize]`: the fix makes the visitor sign in before a delete. The Transform in place stage does not decide that for you. It waits, and each such finding is a row of its card, with three choices:

| Choice | The command | What happens |
|---|---|---|
| **Waive with a reason** | `codelead modernize waive S-004 --reason <WHY>` | The finding stays as it is, with your reason on the record. |
| **Fix this one on purpose** | `codelead modernize answer securityFix=S-004` | The stage's next run fixes it. See [`answer`](codelead-modernize-answer.md#decide-one-finding). |
| **Leave this one open** | `codelead modernize answer securityOpen=S-004` | The finding stays as it is, and the audit pack lists it as open. |

In the [Modernize wizard](../extension/modernize-wizard.md#security-decisions), each row has these choices as buttons. **Waive with a reason** asks for the reason in a text field, then runs this command.

What `waive` writes:

- **The waiver**, in `docs/codelead/security-waivers.json`: the finding's key, your reason, your git user name and the date. It is the same file, and the same record, as the chat's [`/modernize --waive`](../chat-commands/modernize.md#--waive).
- **The card of the stage**, in `.codelead/modernization.json`: the finding's row says `Waived: <your reason>`, and has no more choices. The count of findings that wait goes down by one.

When every finding of the card has a decision, the card's way on is **Go on with your decisions**. The stage's next run fixes the findings marked fix, leaves the open ones, and never touches a waived one.

> [!NOTE]
> **New to this?** A waiver is your word, not CodeLead's. CodeLead never waives a finding by itself, not even in unattended mode. Write the reason for a reviewer: it is the record of why the application keeps the exposure.

### Change a waiver

- **Another reason:** run `waive` again for the same finding. The new waiver replaces the earlier one, and the output says so.
- **A fix or an open before the waiver:** the waiver takes its place. The output says `Your earlier decision on it (…) gives way to the waiver.`
- **Take a waiver back:** this is not built. A waived finding stays waived. The commands `securityFix` and `securityOpen` refuse it.

### What CodeLead refuses

`waive` refuses, records nothing, and exits with code 2 in these cases:

| The case | The words |
|---|---|
| No reason | `Refused: waiving S-004 needs a reason: --reason <why> (…). Nothing was recorded.` |
| An id that the security report does not hold | `Refused: S-099 is not a finding of the security report (docs/codelead/dossier/security-exposure.json holds S-001 to S-012 (12 findings)). Nothing was recorded.` |
| No security report | `Refused: there is no security report to name S-004 in (…): run the read stage first (codelead modernize run read). Nothing was recorded.` |
| The report was written again since the card | `Refused: S-004 is another finding in the security report now (…) than on the stage's card (…): the report was written again since. Run the stage again (codelead modernize run in-place) to see the findings as they are now. Nothing was recorded.` |
| A finding that the stage fixed already | `Refused: S-004 was fixed on purpose already (ev-…): nothing is left to waive. Nothing was recorded.` |
| Transform in place is running | `Refused: Transform in place is running: a waiver is recorded between its runs (…). Wait for it to end (or stop it: codelead modernize stop), then waive. Nothing was recorded.` |

Without the `--reason` option, the command line itself is refused, also with exit code 2.

> [!TIP]
> **For experienced users:** the finding is named by its id, as the security report and the card name it. The ids are numbered again when the survey runs again. So `waive` checks the id against the card's row first: when the report now gives that id to another finding, it refuses. The waiver itself is kept by the finding's key (`class:file:title`), which does not change.

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 2. See [Licence and plans](../concepts/licence-and-plans.md).

## Arguments

- **`<FINDING>`**

  The finding's id, such as `S-004`. It is in the security report, `docs/codelead/dossier/security-exposure.json`, and on the stage's card.

## Options

- **`--reason <WHY>...`**

  Why the finding stays as it is. It is required. The words after it are joined with spaces, so quotes are not needed. Use quotes when the reason holds a character that your shell reads, such as `;`.

- **`-h|--help`**

  Prints the command's help.

## Examples

- Waive a finding that is meant to be so. A shop takes orders from guests, by design:

  ```console
  codelead modernize waive S-004 --reason guests may place orders by design
  ```

  ```output
  Waived S-004 Create accepts a write without [Authorize]: guests may place orders by design. Recorded in docs/codelead/security-waivers.json (1 waiver); the stage never changes it, and the audit pack lists it under 5-security/ with your reason.
  Still waiting for your decision: S-005, S-006, S-007 (3 of 4). Decide each on its row, or answer for all of them at once (codelead modernize answer security=fix-none or security=fix-all).
  ```

- Give the same finding a better reason:

  ```console
  codelead modernize waive S-004 --reason "guests may order; the shop checks each order by hand"
  ```

  <!-- described, not captured -->
  ```output
  Waived S-004 Create accepts a write without [Authorize]: guests may order; the shop checks each order by hand. Recorded in docs/codelead/security-waivers.json (1 waiver; it replaces the earlier waiver of this finding (guests may place orders by design)); the stage never changes it, and the audit pack lists it under 5-security/ with your reason.
  ```

- Waive an id that the report does not hold. CodeLead refuses, and the exit code is 2:

  ```console
  codelead modernize waive S-099 --reason a reason
  ```

  <!-- described, not captured -->
  ```output
  Refused: S-099 is not a finding of the security report (docs/codelead/dossier/security-exposure.json holds S-001 to S-009 (9 findings)). Nothing was recorded.
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The waiver was recorded. |
| `2` | The waiver was refused, and nothing was recorded: no reason, an id the report does not hold, a card the report no longer matches, a finding fixed already, the stage running, a state file that cannot be read, or a folder without the Pro plan. |

## Files

| File | What `waive` does with it |
|---|---|
| `docs/codelead/security-waivers.json` | Adds the waiver, or replaces the earlier waiver of the same finding. See [Extraction dispositions and security waivers](../reference/dispositions-and-waivers.md). |
| `.codelead/modernization.json` | Brings the card of Transform in place up to date: the finding's row, the findings that wait, and the card's ways. A decision to fix or to leave open on the same finding goes. See [Modernization state file](../reference/modernization-state-file.md#a-stages-card-details). |
| `docs/codelead/dossier/security-exposure.json` | Reads it, to find the finding by its id. |

## See also

- [Waive a security finding](../how-to/waive-a-security-finding.md)
- [`codelead modernize answer`](codelead-modernize-answer.md#decide-one-finding): fix one finding on purpose, or leave it open.
- [`codelead modernize`](codelead-modernize.md)
- [The Modernize wizard](../extension/modernize-wizard.md#security-decisions)
- [The audit pack](../modernization/audit-pack.md)
