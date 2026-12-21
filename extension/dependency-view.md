---
title: The dependencies page
description: The rebuild's dependency list as a page in VS Code - what each feature needs before it is built, who says so and why, and how you add, remove and approve.
kind: concept
area: extension
date: 2026-12-21
---

# The dependencies page

The dependencies page shows what each feature of a [rebuild](../modernization/rebuild.md) needs before CodeLead can build it. You read the list by feature, correct it with a reason, and approve it. The page is the list of [`codelead rebuild dependencies`](../cli/codelead-rebuild-dependencies.md), drawn in a tab.

**In short**
- Open it with **CodeLead: Dependencies of the rebuild** in the Command Palette, or with **See the dependencies** in the [Modernize wizard](modernize-wizard.md). It needs the pro plan.
- The page groups the features by area, in the order of the build. Select a feature to see what it needs, and what needs it.
- Each dependency says who says so: the old application, the model, or a person. Each has a reason.
- You add, remove, confirm and approve on the page. Every change asks for your reason. CodeLead makes the change, and the page reads the list again.

![The dependencies page for the Basic Store sample. A box at the top says Not approved yet: 149 dependencies between 85 parts, with the button Approve the list. Under it, Look at these first shows two dependencies that the model says. The tree is narrowed to the Clients area, and Clients: details is selected. A panel at the right shows what Clients: details needs. It needs the data access, Home: index, and Clients: create (form sent). Each has its reason and a Remove button.](../media/extension/dependency-view.png)

## Why it exists

A rebuild has many parts. A **part** is an endpoint of the new API, a screen of the new web application, or a prerequisite. A part often needs another part first. For example, a page calls an endpoint, so CodeLead builds the endpoint first. Such a need is a **dependency**.

The plan works out the dependencies from the old application. The build follows them. A wrong dependency makes the build do work in the wrong order, and a missing dependency makes a part fail. So a person must be able to read the list, correct it, and approve it. A list of 149 lines in a terminal is hard to read. The page shows the same list by feature, with one button for each change.

> [!NOTE]
> **New to this?** A *feature* is one thing that a person does in the application, such as "see the details of a client". In the rebuild, a feature is usually two parts: its endpoint and its page.

## Open the page

There are two ways:

- In the Command Palette, run **CodeLead: Dependencies of the rebuild**. When the window holds several projects, the command asks which one.
- In the [Modernize wizard](modernize-wizard.md), select **See the dependencies** under **Build and verify**. The link shows when the stage **Initialize the rebuild** is done.

The tab is named `Dependencies · <project>`. There is one tab for each project.

The page looks for the rebuild in this order: the project's own folder, then the rebuild folder that the wizard recorded, then `../<project>-rebuild`. The first read takes up to one minute on a slow machine, because CodeLead works out the plan first. No model is called.

## What the page shows

### The state of the list

The box at the top says one of three things:

| The box says | What it means |
|---|---|
| `Not approved yet: 149 dependencies between 85 parts.` | Nobody approved the list. |
| `Approved by <name> on 2026-12-21. Nothing changed since.` | The approval holds for the list as it is now. |
| `Changed since the approval of 2026-12-21: 1 added, 1 removed.` | The list is not the list that was approved. |

**Approve the list** records your approval of the list as it is now. When the rebuild requires an approval, the box also says `The build does not start until the list is approved.` See [The approval where the build starts](../cli/codelead-rebuild-dependencies.md#the-approval-where-the-build-starts).

Under the button is a switch, **Approve by itself in runs nobody attends**:

- **Off** (the default): a run that nobody attends waits for a person.
- **On**: such a run approves the list when it starts.

A rebuild that was made before approvals existed has no switch. The box says `This rebuild was set up before approvals existed. Its build does not wait for one.`

### Look at these first

This block lists the dependencies that deserve a look, in CodeLead's words. Each has a small label:

- **the model**: the model says so, and the old application does not prove it. The line leaves the block when a person confirms the dependency.
- **changed**: the list differs from the list that was approved. A dependency was added or removed since.
- **removed**: a person removed a dependency that the old application proves.
- **not applied**: CodeLead could not apply a person's change.
- **open**: nothing in the plan gives what the part needs.
- **circle**: parts need each other in a circle, so no order can build them.

**Show it** selects the feature in the tree, and marks the dependency in the panel. The block shows five lines, then `and N more`.

### The tree

The tree lists the areas of the application, such as Home, Clients and Orders. In an area, each row is one feature, in the order of the build.

**Foundations** comes first. It holds what has no feature of its own, such as the data access, the sign-in and the menu. Every area builds on it. A feature always shows under its own area, also when another area needs it. So a change that you make never moves a row to another group.

A row shows:

- the feature's title, such as `Clients: details`;
- `look`, when something of the feature is in **Look at these first**;
- the state, such as `both built, not walked`, `page planned`, `waits` or `dropped`;
- how many features it needs: `needs 3`, or `needs nothing`.

Select a row to open it. Under the row, each line names one feature that it needs, with the reason and who says so. When two features share several dependencies, the line says `2 dependencies`. Select that to list them.

Two controls narrow the tree:

- **Find a feature** keeps the features whose title or id holds your text.
- **Only what needs a look** keeps the features that are marked `look`.

### Who says so

Each dependency has one of three labels:

| Label | Who says so |
|---|---|
| **proven** | The old application's code or a recorded [journey](../reference/journeys-format.md) shows it. |
| **the model** | The plan only infers it. Check it. Then confirm it, or remove it. |
| a person's name | That person added it, with a reason. |

### The selected feature

The panel at the right shows the selected feature. On a narrow tab, the panel opens under the feature's row.

- **Its parts**, each with its state: `GET /api/clients/details  built, not walked`.
- **Needs**: each dependency of the feature, with the other feature, the reason, who says so, the kind, and the two parts. The heading counts both: `Needs (3 features, 4 dependencies)`.
- **Inside this feature**: the dependencies between the feature's own parts. Usually, its page calls its endpoint.
- **Needed by**: the features that need this one.

A click on another feature's name selects that feature.

## Change the list

Every change asks **Why?** The reason is required. CodeLead keeps it with your name beside the change, so that the next person knows why the list differs from the evidence.

### Add a dependency

1. Select the feature that needs something.
2. Select **Add a dependency…**. Or drag the feature's row onto the row of the feature that it needs. The row under the pointer says `Drop here: Orders: create will need Clients: index.`
3. Choose what it needs, and the part of each feature when the page asks. A page that needs another feature usually needs that feature's page, and the page chooses it for you.
4. Choose the **Kind**:
   - `data`: it reads or needs data that the other makes;
   - `navigation`: a person reaches it from the other;
   - `structure`: it is built on the other.
5. Write the reason, then select **Save**.

A drop changes nothing by itself. It opens the form, and you can select **Cancel**. While you drag, the hint floats over the rows, and no row moves.

### Remove a dependency

Select **Remove…** on the dependency, write the reason, then select **Remove**. The dependency stays in the list, crossed out, with your reason. When the old application proves the dependency, the page keeps the evidence's reason beside yours.

### Confirm what the model says

A dependency that only the model says has **Confirm…**, above **Remove…**. Use it when you checked the dependency and it is right.

1. Select **Confirm…** on the dependency.
2. Write the reason, then select **Confirm**.

The dependency stays in the list, and the build does not change. An approval that you gave before stays valid. The dependency now reads **the model** and **confirmed by** your name, with your reason under the reason of the model. It leaves **Look at these first**, and its feature loses the `look` mark.

When the dependency is wrong, select **Remove…** instead.

![The dependencies page after a confirm. Look at these first shows one line, where it showed two before. The panel shows Clients: details. Its first dependency on Clients: create (form sent) reads the model and confirmed by Ana. Under the reason of the model is the line Confirmed by Ana, with her reason. That dependency has the buttons Withdraw and Remove. The second dependency still has the buttons Confirm and Remove.](../media/extension/dependency-view-confirmed.png)

> [!NOTE]
> **For team leads:** without a confirm, such a dependency asks for a look for ever, also after the list is approved. A list that always asks for a look is a list that people stop reading.

### Withdraw your change

A dependency that a person added, removed or confirmed has **Withdraw…**. It takes the change back, with a reason:

- For an add, the dependency no longer applies.
- For a removal, the dependency applies again.
- For a confirmation, the dependency stays, and asks for a look again.

### While CodeLead works

The page sends each change to CodeLead as one command. A line at the top says, for example, `Working: Adding the dependency…`. The buttons come back when CodeLead has answered. Then the page reads the list again, and the tree shows the change.

## When CodeLead refuses a change

CodeLead refuses a change that would break the plan. The form stays open, with CodeLead's words in it. Nothing is written. For example, the home page cannot need the clients page, because the clients page already needs the home page:

```output
Refused: page /home/index (home.index:screen) cannot need page /clients/index (clients.index:screen).
It would close a circle:
  page /home/index (home.index:screen)
    would need page /clients/index (clients.index:screen) (your add)
  page /clients/index (clients.index:screen)
    needs page /home/index (home.index:screen): step clients.delete-confirmed-2 of its journey passes through this page
Nothing was written.
To go on, remove one of these dependencies first, then add this one again.
The command to remove one: codelead rebuild dependencies remove <from> <to> --reason "<why>".
```

![The add form of Home: index after a refusal. The form names the parts page /home/index and page /clients/index, the kind data, and the reason The home page lists the newest clients. Under the reason, a red-edged box shows CodeLead's words: Refused, it would close a circle, the two dependencies of the circle, and Nothing was written. The buttons Save and Cancel follow.](../media/extension/dependency-view-refused.png)

To go on, remove one dependency of the circle on the page, then add yours again. See [When a change is refused](../cli/codelead-rebuild-dependencies.md#when-a-change-is-refused).

## When the page cannot show the list

The page shows a box named `The list cannot be shown`, with the reason and what to do. **Read the list again**, at the top right, asks CodeLead again.

| The page says | What to do |
|---|---|
| `No rebuild was found for webapp. The folder ../webapp-rebuild holds no rebuild. …` | Run the stage **Initialize the rebuild** in the wizard, or open the rebuild's own folder. |
| `This CodeLead has no dependency list yet …` | Update CodeLead, then select **Read the list again**. |
| `CodeLead could not be started: the command … was not found. …` | Correct the setting `codelead.command`. See [Commands and settings of the extension](commands.md). |
| `CodeLead did not answer within 180 seconds, 3 times. …` | Select **Read the list again**. |
| `Trust this workspace to read the dependency list …` | Run **Manage Workspace Trust** from the Command Palette. |

## Details

- **The commands.** The page reads with `codelead rebuild dependencies --json`, in the rebuild's folder. A change runs `add`, `remove`, `confirm`, `withdraw`, `approve` or `unattended` of the same command. You can run each by hand, and the page shows the result.
- **Your name.** CodeLead records a change under your git user name, as the command does without `--by`.
- **The files.** CodeLead writes three files in the rebuild's folder, under `docs/codelead/rebuild/`: `dependencies.person.jsonl` (the changes of people), `dependencies.approval.json` (the approval) and `dependencies.json` (the list). You do not need to open them.
- **The page follows the files.** When a file of the list or the plan changes, the page reads the list again. So a change that you make in a terminal shows on the page.
- **What the page checks before it sends.** It sends only ids that are in the list that it read. When the list changed in between, it says so, and asks you to read the list again.
- **An older CodeLead.** The grouping by area needs a CodeLead that says each part's feature. With an older CodeLead, the page shows all the features in one group. A CodeLead made before `confirm` existed answers **Confirm** with `This CodeLead cannot confirm a dependency yet.`
- **The area is not the lane.** [`codelead rebuild`](../cli/codelead-rebuild.md) `--plan` prints lanes, and it puts a part that two areas need in the lane `foundations`. The page does not follow the lanes. It groups a feature by the first word of its id: `clients.details` is under Clients.

## What it is not

- It does not work out dependencies. CodeLead does, from the old application. The page only draws the list.
- It does not call a model, and it costs nothing.
- It does not start the build. See [The Modernize wizard](modernize-wizard.md#5-rebuild).

## Related content

- [`codelead rebuild dependencies`](../cli/codelead-rebuild-dependencies.md)
- [The Modernize wizard](modernize-wizard.md)
- [The rebuild](../modernization/rebuild.md#the-plan-and-its-parts)
- [`codelead rebuild run`](../cli/codelead-rebuild-run.md)
- [Commands and settings of the extension](commands.md)
- [Glossary](../concepts/glossary.md)
