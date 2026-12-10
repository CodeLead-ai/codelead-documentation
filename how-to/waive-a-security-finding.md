---
title: Waive a security finding
description: Decide each security finding that changes who may do what - waive it with a reason, fix it on purpose, or leave it open - one by one or all at once, so that the in-place stage goes on.
kind: how-to
area: how-to
date: 2026-12-09
---

# Waive a security finding

This guide decides the security findings that the modernization program leaves to a person. Most findings of the dossier's security scan are fixed by the in-place transform `S`, under the pins. Two classes are different: their fix changes who may do what. For each such finding, you **waive** it with a reason, you **fix it on purpose**, or you **leave it open**.

**In short**
- A finding of the class `unauthorized-write-action` or `permissive-cors` is a decision for a person. The Transform in place stage waits on it.
- Each finding is a row of the stage's card. It has three choices: **Waive with a reason**, **Fix this one on purpose** and **Leave this one open**. In the [Modernize wizard](../extension/modernize-wizard.md#security-decisions) they are buttons.
- From a terminal, the same choices are [`codelead modernize waive`](../cli/codelead-modernize-waive.md) `<id> --reason <why>`, and [`codelead modernize answer`](../cli/codelead-modernize-answer.md#decide-one-finding) `securityFix=<id>` or `securityOpen=<id>`.
- You can also decide all the findings left at once: `security=fix-none` or `security=fix-all`. A finding's own decision wins over that answer.
- Every waiver, with its reason, goes into `docs/codelead/security-waivers.json` and the audit pack.

## Before you begin

- The program ran up to the Transform in place stage, and the stage waits. Or the dossier exists, and you work by hand in the chat. See [The modernization program](../modernization/the-program.md).
- You know what the application is meant to allow. For example, a shop that takes orders from guests accepts some writes without sign-in, by design.

> [!NOTE]
> **New to this?** The [journeys](../analyst/concepts.md) recorded the application as it is today. A fix that adds a sign-in requirement refuses callers that the journeys saw succeed. That can be right, or it can break what the application is for. So a person decides.

## Read the decisions

1. Look at the stage **Transform in place** in the wizard, or run [`codelead modernize status`](../cli/codelead-modernize-status.md). The stage waits, with a card such as `9 security findings are decisions for a person`.
2. Read the card's reason. It says why the fix changes who may do what. The findings are not in the reason: each one is a row, with its id, its title, its file and line.
3. For each finding, decide: is it meant to be so?

The two classes, and what their fix does:

| Class | What the fix does |
|---|---|
| `unauthorized-write-action` | It adds an authorization requirement: a caller who may write today without signing in is refused. |
| `permissive-cors` | It names the origins that may call with the user's credentials: a site that calls today from another origin is refused. |

## Waive a finding that is meant to be so

1. On the finding's row, choose **Waive with a reason**, and write the reason. Or, in a terminal in the old application's folder:

   ```console
   codelead modernize waive S-004 --reason guests may place orders by design
   ```

   ```output
   Waived S-004 Create accepts a write without [Authorize]: guests may place orders by design. Recorded in docs/codelead/security-waivers.json (1 waiver); the stage never changes it, and the audit pack lists it under 5-security/ with your reason.
   Still waiting for your decision: S-005, S-006, S-007 (3 of 4). Decide each on its row, or answer for all of them at once (codelead modernize answer security=fix-none or security=fix-all).
   ```

2. Write the reason for a reviewer. It is the record of why the application keeps the exposure.

The row then says `Waived: guests may place orders by design`, and has no more choices. A waiver without a reason is refused. A second waiver of the same finding replaces the first, with the new reason. Taking a waiver back is not built.

The chat records the same waiver with [`/modernize --waive`](../chat-commands/modernize.md#--waive) `S-004 --reason <why>`.

## Fix a finding on purpose

1. On the finding's row, choose **Fix this one on purpose**. Or:

   ```console
   codelead modernize answer securityFix=S-005
   ```

   ```output
   S-005 (Edit accepts a write without [Authorize]): will be fixed at the next run of Transform in place (a model call; in approve mode the landing asks you first).
   ```

2. Nothing changes yet. The row says `Will be fixed at the next run`. The stage's next run composes the fix, by the finding's id. It runs it as a change: the patch, the patch check, your yes in approve mode, then the gate with the pins.

> [!CAUTION]
> A fix that adds a sign-in requirement changes what your journeys recorded. The rebuild's walk then sees a refusal where the old application said yes. Record the journeys again, or update them, after such a fix.

## Leave a finding open

On the finding's row, choose **Leave this one open**. Or:

```console
codelead modernize answer securityOpen=S-006
```

```output
S-006 (Delete accepts a write without [Authorize]): left open; the stage does not change it, and the audit pack lists it as open.
```

The row says `Left open`. The audit pack lists the finding as open, with `left open by the person (<date>)`.

## Decide all the findings left at once

The card has two buttons for the findings that have no decision of their own:

| Button | The answer | What it does |
|---|---|---|
| **Leave them open** | `security=fix-none` | Leaves them as they are and runs the stage again: nothing more is changed for them, and the audit pack lists them as open. |
| **Fix them on purpose** | `security=fix-all` | Runs the stage again and lets it fix them (a model call); in approve mode each landing asks you first. |

Once some findings have a decision, the buttons say **Leave the other 5 open** and **Fix the other 5 on purpose**. A finding's own decision wins over the answer for all of them. A waived finding is never fixed by either.

`security=decided` still works: it says that you waived or fixed each finding yourself, for example in the chat.

## Go on

When every finding has a decision, the card says `Every security decision is made: the stage goes on at its next run`. Its button is **Go on with your decisions**. From a terminal, the last line of the decision says it:

```output
Every security decision is made. Then: codelead modernize run in-place.
```

The stage's run then fixes the findings marked fix, leaves the open ones, and never touches a waived one. The transforms that landed before are not run again. The stage ends `done`.

While a finding still waits, the card has no plain **Retry**: a run could only wait again.

You can change a decision until the stage runs with it: choose the other button on the row, or give the other command. See [Decide one finding](../cli/codelead-modernize-answer.md#decide-one-finding).

## Check that it worked

- `docs/codelead/security-waivers.json` lists each waiver with its `key`, `reason`, `by` and `date`. `by` is your git user name.
- `codelead modernize status` shows **Transform in place** as `done`. Its summary counts what happened, for example `7 security findings that change who may do what: 3 fixed on purpose and 4 left open`. A waived finding is not counted there.
- `.codelead/modernization.json` keeps the rows, each with its decision. See [A stage's card details](../reference/modernization-state-file.md#a-stages-card-details).
- After the Hand over stage, the audit pack's `5-security/DISPOSITIONS.md` lists each finding as fixed, open or waived. A waiver has its reason. An open finding that you left open says `left open by the person (<date>)`. A fix that has not landed yet says `to be fixed on purpose at the in-place stage's next run`.

## Details

- **The other classes.** Their fix changes nothing that a legitimate caller does or sees. Examples are output encoding, a parameterized query, a token on a form and a cookie flag. The in-place stage fixes those by itself, under the pins. `securityFix` and `securityOpen` refuse them.
- **The ids.** A finding is named by its id, such as `S-004`, from `security-exposure.json`. The ids are numbered again when the survey runs again. So the commands check the id against the card's row. When the report now gives that id to another finding, they refuse. Then run the stage again to see the findings as they are.
- **The key** of a finding is `class:file:title`, for example `debug-configuration:Web/Web.config:Debug compilation enabled`. The waivers and your decisions are kept by the key. `/modernize --waive` takes the id or the key. Keys written before had `|` between the parts. They still work.
- **While the stage runs**, every decision is refused: the stage reads them when it starts.
- **Without a security report**, a waiver by id is refused: run the read stage first.
- **The file** has the schema `codelead.security-waivers/1`. See [Extraction dispositions and security waivers](../reference/dispositions-and-waivers.md).

## See also

- [`codelead modernize waive`](../cli/codelead-modernize-waive.md)
- [`codelead modernize answer`](../cli/codelead-modernize-answer.md#decide-one-finding)
- [The Modernize wizard](../extension/modernize-wizard.md#security-decisions)
- [Transforms](../modernization/transforms.md)
- [`/modernize`](../chat-commands/modernize.md#--waive)
- [The audit pack](../modernization/audit-pack.md)
- [Extraction dispositions and security waivers](../reference/dispositions-and-waivers.md)
