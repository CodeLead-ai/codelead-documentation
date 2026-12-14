---
title: Narrate the code before you pin it
description: Write the narration of an old application's web project before its pins, by hand or when the program's Pin stage asks, so that the pins prove facts and can plan the database level.
kind: how-to
area: how-to
date: 2026-11-20
---

# Narrate the code before you pin it

This guide writes the **narration** of a web project before its pins. The narration states what each unit of the code does, one plain statement per fact. The [pins](../modernization/pins.md) (tests that record what the code does today) take their facts from it. Without a narration, the Pin stage pins once in memory, counts no facts, and cannot plan the database level.

**In short**
- You narrate by hand with [`/modernize --narrate`](../chat-commands/modernize.md#--narrate) `--project webapp`, or you answer yes to the Pin stage's question `Narrate webapp now? [Y/n]`.
- The narration makes one model call for each unit of the code, and writes `functional-narration.json` and `functional-narration.md`.
- After it, the Pin stage counts its coverage in facts, and runs the database level when facts need it.

## Before you begin

- The dossier exists: the program's Read stage ran, or [`/modernize --plan`](../chat-commands/modernize.md#--plan) ran. See [The dossier](../modernization/dossier.md).
- The web project was built before the survey. The survey reads the built assemblies to list the units. For a .NET Framework project, build on Windows. See [Build .NET Framework projects on Windows](build-on-windows.md).
- A model is set up. The narration runs on the `architect` [role](../concepts/models-and-roles.md). See [Set up local models](set-up-local-models.md).

> [!NOTE]
> **New to this?** A *unit* is a part of the code that the survey found: a controller action, a handler or a data context. A *fact* is one statement about what a unit does, with the numbers of the lines that it describes.

Each declaration of an action is a unit of its own. A form is often two actions with one name: the `GET` that shows it and the `POST` that handles it. They are two units, `webapp/ClientsController.Create` and `webapp/ClientsController.Create-2`. The first declaration keeps the name without a number, so the facts already pinned on it keep their names. The `POST` unit holds what the form does: the checks, the change and where it sends the person next.

CodeLead matches each declaration to one action that the survey found, by the names of its parameters. When two declarations have the same names, their types decide, then their verbs. It never guesses between two declarations: one that matches no action in this way is not narrated. The narration's words then list it as not narrated, with its file and line. Code inside a comment is not a declaration, and a `[NonAction]` method is not an action. An action alone of its name is narrated from its declaration even when the survey wrote its parameters differently.

A controller's own file is read first: `Controllers/<Name>Controller.cs`. When it declares the class `partial`, the other files that declare it `partial` are read too, sorted by their path. A second full copy of the class in another folder is not read, and the narration's words name it. So the same sources give the same unit names on every computer.

## Narrate by hand

Use this way when you want the narration before you start the program, or to narrate again after a change.

1. Open the chat in the old application's folder, or run [`codelead interactive`](../cli/codelead-interactive.md) there.
2. Narrate the web project:

   ```console
   /modernize --narrate --project webapp
   ```

3. Read the first lines. They say how many units the survey found, how many CodeLead reads, and that each one costs a model call:

   <!-- described, not captured -->
   ```output
   Narration: 65 units from the structural inventory (project webapp); one model call each.
   Narration: 65 of 65 units to read (no narration in the bundle yet); 0 kept.
   [1/65] <unit>: 2 statements
   …
   Narration written: docs/codelead/dossier/functional-narration.md — <n> statements over 65 units (<n> rules, <n> data, <n> outputs), <n> discarded.
   ```

   On the Basic Store sample, a recorded run narrated 51 units in about 11 minutes on a local model. That run had one unit for each name. With one unit for each declaration, the sample has 65 units: 14 more, one for the `POST` of each form.

When the survey listed no unit, nothing is narrated, and no model is called. Here with `--limit 2`:

```console
/modernize --narrate --limit 2
```

```output
Narration: 0 units from the structural inventory, first 2; one model call each.
Nothing to narrate: the structural inventory lists no action, handler or EF context with a declaring source file.
```

Build the project, run the Read stage again ([`codelead modernize run`](../cli/codelead-modernize-run.md) `read`), then narrate.

> [!TIP]
> **For experienced users:** `--limit <N>` reads at most N units. Use it to see the cost and the quality of the statements on two or three units first. The next run reads the rest.

CodeLead writes the file after each unit. If the narration stops in the middle, for example when you close the chat, the units read so far are kept. Run the same command again, and it goes on from there. Only one narration writes the file at a time. A change that another command makes to the file meanwhile, such as a pin's promotion, stays.

A narration may refuse to start because another one may be writing the file. Its words name the lock file, for example `docs/codelead/dossier/functional-narration.json.lock`. Run `/modernize --narrate --unlock` in an interactive chat. It shows the holder's process, host and start time, or says what is unknown. It removes a certainly stale local lock; otherwise it asks `Remove this narration lock anyway? [y/N]`. Stop the holder before answering yes. No keeps the lock, and unattended use removes nothing. The command starts no narration and calls no model. Then retry the Pin stage.

If a narration could not replace its file, close the program holding it open and retry. The next narration removes unfinished temporary text while holding its lock and rereads units not saved in the real file. A leftover file never overwrites a pin promotion.

## Narrate again after a change

Run the same command again: `/modernize --narrate --project webapp`. CodeLead reads only the units that need it:

- a unit that the narration does not have yet;
- a unit whose code changed since it was narrated;
- a unit whose reading failed before.

Every other unit stays as it is. Its statements keep their status and their numbers, so the facts that pins proved stay `Pinned`.

For example, you extracted the model again and 14 actions are new. An older narration has no unit for the `POST` of a form, and the Basic Store sample has 14 forms. The first line says what CodeLead reads:

<!-- described, not captured -->
```output
Narration: 14 of 65 units to read (14 new); 51 kept. About 3 minutes.
```

That is 14 model calls, not 65. Then extract again: `codelead modernize run model`, or `codelead model --source . --project webapp`. Those features then have their facts, and their gaps in the feature map are gone (see [Gaps](../modernization/system-model.md#gaps)).

When nothing changed, CodeLead calls no model and leaves the file as it is:

```output
Nothing to read: all 65 units are narrated and unchanged.
```

Some cases to know:

- **A unit made by an older narration.** Such a unit has no mark of its text, so CodeLead cannot see if its code changed. It keeps the unit while the feature map still gives it to its action. It says how many such units it kept.
- **A changed unit with pinned facts.** CodeLead does not read it again for now. A new reading would set its pinned statements back to `Inferred`. It says how many such units there are.
- **A changed unit whose fact the pins' records name**, for example a fact a pin missed twice. CodeLead does not read it again for now: the record would then point at another statement.
- **Two controllers with one name**, for example one in an area. Each unit keeps its own entry. When a pin's record names a fact of that name, CodeLead cannot tell which one it means, and reads neither.
- **A new action added above others of the same name.** The units of that name would change their numbers. When nothing names their facts, each unit keeps its facts under its new number, and only the new action is read. Otherwise none of them is read, and the line says why.
- **A unit no longer in the code.** CodeLead keeps it as it is, and says so.

To read every unit again, add `--all`. CodeLead first says what that changes. Pinned or proven statements go back to `Inferred`, and facts in the pins' records would point at other statements. When there are any, it asks once. No is the recommended answer. Without a person to ask, `--all` is not taken. With `--project` or `--limit`, `--all` reads only those units, and keeps the others. `--all` does not keep the entry of a unit that is no longer in the code.

## Let the Pin stage narrate

The program's Pin stage checks for a narration before it pins. When the web project has none, it says what it will do, why, and how long it takes:

<!-- described, not captured -->
```output
Narration first: the pins take their facts from it, and webapp has none. CodeLead narrates it (/modernize --narrate --project webapp): a model call for each of its 65 units; how long it takes is not known yet (no narration here has recorded its time per unit).
Narrate webapp now? [Y/n]
```

1. Press **Enter**. Yes is the recommended answer, "the pins take their facts from it".
2. Wait while CodeLead narrates the project. Then the stage pins on the narration's facts.

A narration records how long its units took. A later narration in the same folder then gives an estimate, such as `about 11 min (51 units × 13 s a unit, as the last narration here took)`.

The narration may miss units of the web project, for example 14 new actions. Then the stage reads those units first, the same way:

<!-- described, not captured -->
```output
Narration first: the pins take their facts from it, and 14 units of webapp are not narrated as the code stands. CodeLead reads them (/modernize --narrate --project webapp --keep-failed) and keeps the rest. Narration: 14 of 65 units to read (14 new); 51 kept. About 3 minutes.
Narrate webapp now? [Y/n]
```

In unattended mode, the stage narrates without asking. It never reads every unit again by itself.

A unit may have failed before on the same code and the same model. The stage does not read it again by itself: it would fail again at every run. Its line says so, for example `1 unit failed before on <model> with the same source: not read again by the program`. Your own `/modernize --narrate --project webapp` reads that unit.

When you answer no, the stage remembers it for the same units. It does not ask again until something changes, and goes on with the narration as it is.

## Know what happens without a narration

When you answer no, the stage pins once in memory, as before. Its summary says what is missing and how to make it:

<!-- described, not captured -->
```output
… Coverage in facts is not available and the database level cannot be planned: webapp has no narration (you declined it; /modernize --narrate --project webapp makes it).
```

The pins still land, and the gate runs them. But nothing counts what they prove, and the store's rules at the database level stay unpinned.

When the stage cannot ask, for example when `codelead modernize` runs with no terminal attached, the question is declined. The words in parentheses then read `no answer could come here` in place of `you declined it`.

## Check that it worked

- `docs/codelead/dossier/functional-narration.md` exists, and lists statements for the units of `webapp`.
- After the Pin stage, [`codelead modernize status`](../cli/codelead-modernize-status.md) shows a `Coverage:` line under the stage, in facts.
- The Pin stage's outputs list `functional-narration.json` and `functional-narration.md` when the stage made them.

## Details

- **The files.** `functional-narration.json` and `functional-narration.md`, in `docs/codelead/dossier/`. Every statement starts as `Inferred`. A pin that proves it changes it to `Pinned`. A unit read in a later run records when it was read and by which model.
- **What is dropped.** A statement whose lines fall outside its unit is dropped, and counted as `discarded`.
- **A narration that states nothing.** The narration can write no fact of the project. The stage then says so, and pins as it would without a narration.
- **No unit to narrate.** The stage says `Narration: not made: webapp has no narration, and the survey's structure lists no unit of it to narrate`. Build the project, run the Read stage again, then the Pin stage.
- **Cost.** One model call for each unit. With a paid provider, a narration costs money. See [Set up remote models](set-up-remote-models.md#read-the-cost-of-the-calls).

## See also

- [Pins](../modernization/pins.md)
- [The dossier](../modernization/dossier.md#the-narration)
- [`/modernize`](../chat-commands/modernize.md#--narrate)
- [The modernization program](../modernization/the-program.md)
- [The eight stages](../modernization/the-eight-stages.md)
- [Tutorial: modernize a .NET Framework application](../tutorials/modernize-a-dotnet-framework-app.md)
