---
title: The Modernize wizard
description: The wizard page over the modernization program - its six steps, what each button runs, the answers it asks for, its problem card, and what it shows when something is refused.
kind: concept
area: extension
date: 2026-12-09
---

# The Modernize wizard

The Modernize wizard is a page in VS Code that drives the [modernization program](../modernization/the-program.md). It shows the eight stages of a modernization as six steps, with the status of each, and one button for each thing that you do. Every button runs a `codelead modernize` command in a terminal that you can read, and the page shows that command under the button.

**In short**
- Open the wizard with the rocket, **Modernize this application**, in the [Modernization view](modernization-view.md). It needs the pro plan.
- You select **Start**, record the journeys, select **Continue**, give two answers, and select **Save**. CodeLead runs the other stages by itself.
- A stage that fails shows a card with the reason and one button for each way to go on. Each button says what it does, what it leaves, and what you lose.
- The page reads `.codelead/modernization.json` and follows it. It never calls a model.

![The wizard at the step Read. The page Modernize · store has six steps. Step 1, The application, is done. Step 2, Read, is running for 1m 12s, with links to the dossier and the sitemap. A Stop button follows, with the lines The same, by hand and In chat.](../media/extension/modernize-wizard-read.png)

## Why it exists

A modernization has eight stages and many commands. A person can forget a command, or run one too early. The wizard shows where the program stands, and offers only the buttons that make sense now. Nothing is hidden: each button shows the exact command, so you can run it by hand in a terminal or type it in the chat. This page describes the wizard. For the stages themselves, read [The eight stages](../modernization/the-eight-stages.md). For a full run on the Basic Store sample, follow the [tutorial](../tutorials/modernize-a-dotnet-framework-app.md).

## Open the wizard

1. Open the old application's folder in VS Code. It must hold `.codelead/config.json`. See [Install the extension](install.md#initialize-a-folder).
2. In the **Modernization** view, select the rocket, **Modernize this application**. You can also run **CodeLead: Modernize this application** in the Command Palette.
3. When the window has several projects, choose one in the list **Modernize which project?**.

The tab `Modernize · <project>` opens. On the free plan, the rocket is hidden, and the command says "CodeLead: modernization requires Pro." See [Licence and plans](../concepts/licence-and-plans.md).

## The page

The top of the page says `Read the application, record its journeys, then rebuild with evidence at every stage.` Under it is a checkbox: **skip npm install (the rebuild's dependencies are installed already)**. It adds `--no-install` to the commands `next`, `continue` and `run`. It is off by default.

The six steps follow, each with its status: **pending**, **running** (with a spinner), **waiting for you**, **done**, **failed** or **skipped**. The current step is open. Select a step's title to open or close it.

| Step | The stages of the program | What you do |
|---|---|---|
| 1. The application | None: the start | Type the address, choose the mode, select **Start**. |
| 2. Read | `read` | Wait. Select **Stop** to stop it. |
| 3. Recordings | `recordings` | Record the journeys with the Analyst, then select **Continue**. |
| 4. Your answers | `rebuild-init`, its answers | Choose **Identity**, type **Database**, select **Save**. |
| 5. Rebuild | `pins`, `in-place`, `model`, `rebuild-init`, `rebuild` | Answer the run's questions on the page. Use **Retry** on a problem. |
| 6. Done | `audit` | Bring back the cards, the evidence records and the audit pack. |

Under a stage's buttons, small type gives the same command, by hand and in the chat. Under a card's buttons, it gives the command by hand. For example:

```output
The same, by hand: codelead modernize start --base http://localhost:5080/
In chat: /modernize --run read
```

### 1. The application

The step shows the **Folder**, the **Web project** and the **Kind**. Before Read runs, the last two say "Identified when Read runs".

- **Application address**: the address of the running old application, for example `http://localhost:5080/`. It is optional. With it, the Read stage also explores the screens. You can change it until the program starts.
- **Mode**: **Approve each landing** (the default), or **Run unattended**. See [Approve mode and unattended mode](../modernization/the-program.md#approve-mode-and-unattended-mode). After the start, you can change it here whenever no stage is running: choose the other mode, then select **Change to …**. It applies from the next stage on. The page runs [`codelead modernize mode`](../cli/codelead-modernize-mode.md) for you.
- **Start** runs `codelead modernize start`, with `--base <address>` and `--unattended` when you chose them.

When the folder holds several web projects, the program refuses to start and names them. The page then shows the list **Choose web project**. Choose one and select **Start** again: the command gets `--project <name>`.

### 2. Read

The step says `Read the code and explore the application's screens. The dossier and sitemap appear here as they are written.` It shows the time so far, and a link to each output, such as `docs/codelead/dossier/DOSSIER.md`. A dossier page opens as a page of the Modernization view. While the stage runs, **Stop** runs `codelead modernize stop`. See [The dossier](../modernization/dossier.md).

### 3. Recordings

The program waits for you here. The step shows the program's own instructions, for example the title "Record the journeys" with what to record and how.

1. In the [Analyst view](analyst-view.md), select **+**, **Record a journey**, and walk through the application.
2. The recordings appear in the step's list as you make them. A click opens the recording page.
3. When the journeys that you need are recorded, select **Continue**. It runs `codelead modernize continue`.

See [Record a journey](../analyst/record-a-journey.md).

### 4. Your answers

![The step Your answers, waiting for you. Two read-only rows show Rebuild folder ../store-rebuild and Template dotnet-next-shadcn. The program's reason names the two answers. The fields Identity and Database follow, then Save.](../media/extension/modernize-wizard-answers.png)

"The program supplies the rebuild folder and template. Choose how the rebuilt application handles accounts and data."

- **Rebuild folder** and **Template** are read only. The program fills them: `../<folder>-rebuild` and `dotnet-next-shadcn` by default.
- **Identity**: **Keep** keeps the old application's accounts. **Drop** drops the sign-in. With **Keep**, no part of the rebuild's plan builds the directory that checks a password outside Development and the tests. The plan says so in a note, and a person adds it. See [The rebuild](../modernization/rebuild.md#the-manifest).
- **Database**: the name of the connection string that the new API reads, or `sample-seed`.
- **Save** runs `codelead modernize answer identity=<keep|drop> database=<name>`, then `codelead modernize next`.

The step stays **pending** until the program asks for the answers, then says **waiting for you**, and **done** once they are recorded. See [The answers](../modernization/the-program.md#the-answers).

### 5. Rebuild

The step says `The program runs the remaining stages in order and stops when it needs your answer.` It tells you to follow the output in **CodeLead: modernize**. It lists the stages, each with its status, its time, its outputs, its evidence records and its command:

- **Pin the contracts** (`pins`). See [Pins](../modernization/pins.md).
- **Transform in place** (`in-place`). See [Transforms](../modernization/transforms.md).
- **Extract the model** (`model`). See [The System Model](../modernization/system-model.md).
- **Initialize the rebuild** (`rebuild-init`).
- **Build and verify** (`rebuild`). See [The rebuild](../modernization/rebuild.md).

A click on an evidence id opens the record's page. When `.codelead/rebuild-report.html` exists in the project's folder, the step shows the rebuild report under the list.

Under **Pin the contracts**, a muted line says: "When the project has no narration, the stage asks whether to write one first. Yes is recommended."

Under **Transform in place**, a muted line counts the security findings that another transform or the rebuild closes, with their classes. For example: "1 finding is closed by another transform or the rebuild: end-of-life-runtime". You decide nothing for them.

Under **Extract the model**, the stage asks about each finding of the extraction gate that needs a person. For example: "Is the display template Views/Shared/DisplayTemplates/Tag.cshtml still used by the application?". You answer with a button, and with one short sentence when you give your own reason. You never write a file by hand. See [Explaining a finding](../modernization/system-model.md#explaining-a-finding).

In approve mode, the commands ask before each landing. The question appears on the page, under its stage. See [When the run asks you a question](#when-the-run-asks-you-a-question).

### 6. Done

The step shows the audit stage's outputs, such as the audit pack's page. A short list says what to bring back: the cards parked on the board, the evidence records for the landings, and the audit pack. See [The audit pack](../modernization/audit-pack.md).

## When the run asks you a question

In approve mode, a stage asks before each step that changes your code. For example: "Apply this patch?" or "Run validation now?". The question appears on the page, under its stage. You do not need the terminal.

- The stage reads **waiting for you**, not running. The step's header reads the same.
- The card shows the question, and a few lines that say what it is about. For a patch, these are its files and the result of the patch check.
- There is **one button for each answer**. The answer CodeLead recommends is filled, and its label ends with "recommended". A line says why.
- **Stop the run** ends the run. The question is not answered.

![The step Rebuild with a question. The stage Transform in place reads waiting for you. A card asks Apply this patch? and lists the patch's files and the patch check's result. Two buttons follow: Yes, recommended, which is filled, and No. Stop the run is below, with its command by hand.](../media/extension/modernize-wizard-question.png)

Select an answer. The page says "Sending your answer…" with the seconds, then "Answer sent". The run goes on in a moment. On a slow machine, CodeLead can take up to a minute to start; the buttons cannot be pressed twice meanwhile.

**A step that is hard to undo.** Some steps cannot be taken back. An example is a walk that sends forms to the old application. The card then says **Hard to undo**, with what the step does. No answer is recommended, and no button is filled. Nothing is chosen for you.

**A gate entry that could not be started.** Sometimes the gate cannot start one of its entries on this machine. The card then says so, and says which case it is:

- A program is missing on this machine. For example: "The program `dotnet` was not found on this machine. Install it, then choose Run the gate again." **Stop** is recommended: you can install the program.
- The entry is CodeLead's own, such as the security scan's entry. Its program is there. "This entry is CodeLead's own, and it could not start. You cannot fix this here. Set it aside with a reason, or skip this stage." **Set aside** is recommended. You still give the reason: CodeLead never sets an entry aside by itself.
- Any other case: "It could not be started, and CodeLead cannot tell why from here."

CodeLead also looks at the machine first. When it finds the cause for sure, the card says so, with the one step that fixes it. For example: "The program `vitest` is a tool of this project (…). Run npm install in the project's folder, then choose Run the gate again."

It has three buttons. **1** runs the gate again. **2** sets the entry aside, and a second card asks your reason. **3** stops. No repair is offered, and no model is asked for a patch. Under each button, a line says what it does, what it leaves and what you lose. For **2**: "The change still lands, without this one check. Every other entry of the gate runs." It leaves: "The entry stays declared: the next landing runs it again. The record keeps the entry, why it could not start, and your reason." See [A gate entry that could not be started](../chat-commands/modernize.md#a-gate-entry-that-could-not-be-started).

**Advice from the model.** Sometimes CodeLead's own words cannot say how to fix it, as for CodeLead's own entry. Then the repair role's model writes the steps a person can do on this machine, once. With no repair role, the default model writes them. The card shows them under the question, with the label "Advice from the model (<model>). CodeLead did not check it". For example:

- "1. The cause is CodeLead's own entry: cmd.exe read the | in its arguments as a pipe. You cannot fix this here."
- "2. Choose Set aside with a reason; the rest of the gate still runs."

The buttons stay the same. CodeLead never runs a command or changes a file because of the advice. An unattended run asks it too, and puts it on the stage's card. When no advice comes, one line says why, and the card is as before. An older extension does not show the advice; `codelead modernize status` does. The switch is `failureAdvice` in the [configuration](../reference/configuration.md#failureadvice). See [Advice from the model](../chat-commands/modernize.md#advice-from-the-model).

**What each answer means.** On the program's own questions, every answer carries three lines. They say what it does (`does`), what it leaves behind (`leaves`), and what you lose by it (`loses`). The page shows them under the button. A terminal shows them on an indented line under the numbered answer. An older page ignores them.

**When you are in another file.** VS Code shows a notification: "CodeLead asks: Apply this patch?", with the button **Open the wizard**. The wizard's tab reads "waiting for you", and the Modernization view shows a badge. Each question is announced once.

**When your answer is not taken.** The card says **Not answered**, with the program's own line. For example, the run asked a new question a moment before your click. The buttons come back. Answer the question that is there now.

**A run started in a terminal.** The card is the same. It has one more line: "This run was started in a terminal: typing the answer there works too."

> [!NOTE]
> **New to this?** A question waits as long as you need. The run does nothing while it waits.

> [!TIP]
> **For experienced users:** the same answer by hand is [`codelead modernize answer`](../cli/codelead-modernize-answer.md) `--question <ID> <VALUE>`. The card shows the line with the question's id. The page starts its runs with `--answers channel`, so that a run waits for the page's answer.

The page needs extension 0.7.19 or later, and a CodeLead that knows `--answers`. With an older CodeLead, the questions are asked in the terminal **CodeLead: modernize**, as before: type `y` or `n` and press Enter.

## When a stage was interrupted

A restart of the machine, a power loss or a closed window can end a stage's process before the stage ends. The page then shows the stage as **interrupted**, not running. Nothing is running.

The stage's card has two buttons:

- **Retry**: runs the stage again. What it finished before is kept.
- **Skip this stage…**: goes past the stage, with your reason. See [Skip a stage](#skip-a-stage).

There is no **Stop**, because there is nothing to stop. The other buttons of the page work as usual.

The page needs extension 0.7.18 or later.

## When a stage fails or waits

A stage that failed, or that waits for you, shows a card with a yellow border:

- The title and the reason, in the program's words.
- **How to continue**: the fix, in full.
- **Retry**: runs the stage again with the line that the program gave, for example `codelead modernize run rebuild`.
- **Stop**: runs `codelead modernize stop`.
- **Skip this stage…**: goes past the stage, with your reason. See [Skip a stage](#skip-a-stage).

![The step Rebuild with a failed stage. Four stages are done, with their evidence links. Build and verify failed. A problem card titled The acceptance walk could not connect gives the reason and How to continue. Retry and Stop follow, each with its command by hand.](../media/extension/modernize-wizard-problem.png)

**Retry** runs only a `codelead modernize run <stage>`, `next` or `continue` line. Any other line is refused with "This retry line is not a supported modernization command. Run the displayed line by hand after checking it."

### The ways on a card

Each problem also names its **ways on** as data, in `problem.ways` of the state file. Each way is one button, and runs one command of the program. No way is a chat command or a git command, and none says "read the lines above". A page that reads the ways shows them in their order:

- **The safe button first.** Exactly one way is safe: it takes nothing back, loses no work and spends nothing by itself. Most often, it is **Skip this stage** for a stage that calls a model, and **Retry** for one that calls none.
- **A retry only when something can differ.** Its line says what. For example: "Runs only the gate on the tree as it is: no preflight, no patch, no model call. It passes only if what stopped the entry was fixed since." When nothing can differ, there is no retry. An example is a patch that the check refuses for a path that it never allows.
- **What it leaves and what you lose.** For example, **Skip this stage** says "The stage is not run. Nothing of it changes the code."
  - It leaves: "What it would have fixed stays as it is; the audit pack keeps your reason."
  - It loses: "Everything this stage still had to do, until you run it again."
- **A way can ask for words.** A skip asks for your reason. An answer can ask for a value, such as the path of a copy of the database file.

**Set aside or skip?** Both let you go on. **Set aside with a reason** keeps the stage: its change still lands, without that one gate entry, and the record keeps your reason. **Skip this stage** does not run the stage at all. When a patch was already applied before the card, the skip leaves it in the tree as it is, not validated and not committed. **Run this stage now** later judges it by its gate alone. Nothing is taken back by itself.

A skipped stage has its own way: **Run this stage now** (`codelead modernize run <stage>`).

An unattended run that needs your answer has a way that changes the mode: **Answer here in approve mode** runs `codelead modernize mode approve`, then the stage. See [`codelead modernize mode`](../cli/codelead-modernize-mode.md).

### Before each stage

Before a stage starts, the program checks its ground and puts right what it can. It says one line for each thing that it did. Each line starts with `Before the stage:`.

- **A landing that is not committed.** An earlier run can leave a landing applied, validated and not committed. It gets the question "Commit the landing of T1 on webapp.Data (landed 2026-12-07) now?", once in a run. Only the landing's own files and CodeLead's records of it are committed.
- **Changes that belong to no landing.** The program names them. Before Pin and Transform in place, it also asks once in a run: go on, or stop. **Go on** is recommended when they are all new files that git does not track. When a tracked file is changed, no answer is recommended: the stage's patches and gate run over that change. An unattended run is never held by them: it names them in one line and goes on. Before any other stage, they are only named.
- **The gate.** Before Pin and Transform in place, and before any model call, the gate runs once on the tree as it is. An entry that cannot start gets the three answers above, with "Nothing was changed.". An entry that fails before any change is said so, and you set it aside with a reason, or stop. No repair is offered for it. When the failure is the machine's, such as a tool of the wrong version, CodeLead says what it knows. When it knows no fix, the card carries the model's advice too. When the gate passed on this same tree before, it does not run again.
- **The program's own files.** A stop file of the rebuild that an earlier `codelead modernize stop` left is taken away, when no rebuild run is alive.

The program never restores, stashes, cleans or resets a file. It only names and asks.

### Skip a stage

A stage that failed or waits for you can be skipped, except the recordings. Skip it when the cause cannot be fixed now, and the program must go on without it.

1. Select **Skip this stage…**. A field opens: **Reason for skipping <stage>**.
2. Type why. The reason is required. Without it, the page says "Say why this stage is skipped: the audit pack keeps the reason".
3. Select **Skip stage**. It runs `codelead modernize skip <stage> --reason '<your reason>'`. The line under the button shows it, quoted for your shell.

![The failed stage Build and verify, with its problem card, Retry and Stop. Below them, Skip this stage is open. The field Reason for skipping Build and verify holds a reason: the acceptance server is unavailable, and the team will verify it later. The Skip stage button follows, with the same command by hand.](../media/extension/wizard-skip-reason.jpg)

The skipped stage then shows a muted line: "Skipped by you on <date>: <reason>". The skip does not run the next stage. When a stage is skipped, stages are pending, and no stage failed or waits, a separate **Continue** button appears under the steps. It runs `codelead modernize next`. See [`codelead modernize skip`](../cli/codelead-modernize-skip.md).

### Security decisions

The Upgrade in place stage can wait on security findings whose fix changes who may do what. Its ways on are in `problem.ways`. **Leave them open** records `security=fix-none`, then runs the stage again: it is the safe way. **Fix them on purpose** records `security=fix-all`, then runs the stage again. **Skip this stage** comes last. With an older CodeLead, the card keeps the program's full explanation, and lists each finding with two lines for the chat:

- `/modernize --waive <finding> --reason <why>`: waive it, with your reason.
- `/modernize --transform S --security <finding>`: fix it on purpose.

Each line has two buttons. **Copy** copies the line. **Open the chat** puts the line in the chat's message box, and does not send it: you complete the reason, then send it yourself.

Three plain answers follow, each with its command by hand:

| Button | What the stage does then | The command |
|---|---|---|
| **I decided each one** | It leaves each finding as you decided: waived with its reason, or fixed on purpose. | `codelead modernize answer security=decided` |
| **Fix them all** | It fixes every open decision finding on purpose, never a waived one. | `codelead modernize answer security=fix-all` |
| **Leave them open** | It leaves them open. Waive each with its reason, so that the audit pack says why. | `codelead modernize answer security=fix-none` |

The card has no **Retry** while the findings wait. Once one of the three answers is recorded, **Run the stage again** appears. See [Waive a security finding](../how-to/waive-a-security-finding.md).

![The stage Transform in place, waiting for you. A muted line says 1 finding is closed by another transform or the rebuild: end-of-life-runtime. The card 2 security findings are decisions for a person gives the program's explanation. The findings S-003 and S-004 each show a waive line and a fix line, each with Copy and Open the chat. The buttons I decided each one, Fix them all and Leave them open follow, each with its help and its command. Stop and Skip this stage come last.](../media/extension/wizard-security-decisions.jpg)

> [!TIP]
> **For experienced users:** the waiting card of the Pin stage can say that facts still wait at a lower level. **Retry** runs the stage again. To accept the coverage, run `codelead modernize answer pins=enough` in the terminal. See [Pins](../modernization/pins.md). The Build and verify stage can wait too, with the parts of the rebuild that wait for you. To go on with what is built, run `codelead modernize answer rebuild=enough` in the terminal. See [The eight stages](../modernization/the-eight-stages.md#7-rebuild).

## When a command is refused

The program refuses a command with exit code 2. A refusal is not a failed stage. The page shows a card **Refused** with the last lines of the terminal, and no **Retry**. It adds: "After resolving this, refresh to return to the program's current stage". A skip or a security answer that ends with exit code 1 shows its own output in the same card, not a general failure. Typical refusals:

- A program that runs in another process. The program holds one run at a time, with the folder's run lock. See [One program at a time](../modernization/the-program.md#one-program-at-a-time).
- `start` in a folder with several web projects, without `--project`.
- A state file that cannot be read.

While a command of the page runs, its other buttons are off. A button that is off always says why, beside it. For example: "A command of this page is running. Wait for it to end, or press Stop."

## What the page shows when it cannot work

| Message | What it means | What to do |
|---|---|---|
| "This CodeLead has no `modernize` command yet. Update CodeLead, or run the steps by hand:" | The installed CodeLead is older than the program. The page lists the manual commands in order. | [Update CodeLead](../how-to/update-codelead.md), or run the listed commands. |
| "CodeLead is slow to answer, trying again." | CodeLead did not answer in time. The page asks again by itself, with a longer limit each time. A question that waits can still be answered. | Nothing. The buttons work once CodeLead answers. The line "What the page knows about CodeLead" at the bottom says when it last asked. |
| "The command `codelead` was not found on this machine. Install CodeLead, or set codelead.command to its full path, then refresh this page." | The command is not installed, or the setting names a wrong path. | Install CodeLead, or correct the setting `codelead.command`. |
| "Trust this workspace to run modernization." | The folder is not trusted. | Trust the folder in VS Code. |
| "The modernization state could not be read. Check .codelead/modernization.json, then refresh this page." | The state file is not valid. | Fix or restore the file, then select **Refresh**. See [Modernization state file](../reference/modernization-state-file.md). |

## How the page works

- **One terminal.** Every command runs in the terminal **CodeLead: modernize** of the project. The page reuses it. When the terminal closes, a running command stops.
- **The state file.** The page reads `.codelead/modernization.json`. It refreshes when that file, the rebuild report or `analyst-recordings/` changes. It also reads everything again every 30 seconds while it is on screen, and at once when you come back to its tab. So a page left open for hours shows the true state when you return. **Refresh** at the bottom does the same by hand.
- **Stage names.** Each stage shows its title from the state file. When the file has no title for a stage, for example before the program starts, the page uses the stage's short name. The eight short names are Read, Observe, Pin, Upgrade in place, Model, Set up the rebuild, Rebuild and Hand over.
- **Two commands for Save.** The answers run first. `next` runs only when they succeed.
- **Safe values.** The page sends fixed verbs and separate words. On Windows, it refuses a value with `%`, `!`, `^` or quotes: "This Windows command contains a cmd expansion character. Use a plain path or connection name."
- **No model, no secrets.** The page never calls a model and never reads `.env`. Its links open only files inside the project, never `.env` files or session logs.

> [!NOTE]
> **For team leads:** the wizard, the terminal commands and the chat's `/modernize --run` drive the same program and the same state file. A person can start in the wizard and continue in a terminal. Every landing writes an [evidence record](../concepts/evidence-records.md).

## What it is not

- **Not a second program.** The wizard runs the `codelead modernize` commands. It adds no stage and no rule.
- **Not the only status view.** [`codelead modernize status`](../cli/codelead-modernize-status.md) prints the same state.
- **Not for Web Forms pages.** The program reads ASP.NET MVC in full. See [What works today, and what does not](../modernization/index.md#what-works-today-and-what-does-not).

## Related content

- [The modernization program](../modernization/the-program.md)
- [The eight stages](../modernization/the-eight-stages.md)
- [Tutorial: modernize a .NET Framework application](../tutorials/modernize-a-dotnet-framework-app.md)
- [`codelead modernize`](../cli/codelead-modernize.md), [`codelead modernize start`](../cli/codelead-modernize-start.md) and [`codelead modernize answer`](../cli/codelead-modernize-answer.md)
- [`/modernize`](../chat-commands/modernize.md)
- [The Modernization view](modernization-view.md) and [The Analyst view](analyst-view.md)
- [Modernization state file](../reference/modernization-state-file.md)
