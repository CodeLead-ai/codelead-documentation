---
title: The Modernize wizard
description: The wizard page over the modernization program - its six steps, what each button runs, the answers it asks for, its problem card, and what it shows when something is refused.
kind: concept
area: extension
date: 2026-12-24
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
| 4. Your answers | `rebuild-init`, its answers | Choose **Identity** and **Database** from their lists, select **Save**. |
| 5. Rebuild | `pins`, `in-place`, `model`, `rebuild-init`, `rebuild` | Answer the run's questions on the page. On a problem, choose one of the card's buttons. |
| 6. Done | `audit` | Bring back the cards, the evidence records and the audit pack. |

Under a stage's buttons, small type gives the same command, by hand and in the chat. Under a card's buttons, it gives the command by hand. For example:

```output
The same, by hand: codelead modernize start --base http://localhost:5080/
In chat: /modernize --run read
```

### 1. The application

The step shows the **Folder**, the **Web project** and the **Kind**. Before Read runs, the last two say "Identified when Read runs".

- **Application address**: the address of the running old application, for example `http://localhost:5080/`. It is optional. With it, the Read stage also explores the screens. You can change it until the program starts. The application must answer at the address: start it yourself, or let CodeLead start it. See [Start the old application for CodeLead](../modernization/source-run-profile.md).
- **Mode**: **Approve each landing** (the default), or **Run unattended**. See [Approve mode and unattended mode](../modernization/the-program.md#approve-mode-and-unattended-mode). After the start, you can change it here whenever no stage is running: choose the other mode, then select **Change to …**. It applies from the next stage on. The page runs [`codelead modernize mode`](../cli/codelead-modernize-mode.md) for you.
- **Start** runs `codelead modernize start`, with `--base <address>` and `--unattended` when you chose them.

When the folder holds several web projects, the program refuses to start and names them. The page then shows the list **Choose web project**. Choose one and select **Start** again: the command gets `--project <name>`.

### 2. Read

The step says `Read the code and explore the application's screens. The dossier and sitemap appear here as they are written.` It shows the time so far, and a link to each output, such as `docs/codelead/dossier/DOSSIER.md`. A dossier page opens as a page of the Modernization view. While the stage runs, **Stop** runs `codelead modernize stop`. The stage waits with the card **Start the old application** when nothing answers at an `http` address of this machine and no run profile is recorded. The card gives the way out, then **Retry**. See [The dossier](../modernization/dossier.md).

### 3. Recordings

The program waits for you here. The step shows the program's own instructions, for example the title "Record the journeys" with what to record and how.

With the extension 0.7.48 or later, the step's main button is **Record a journey**. **Continue** is the second button until a recording of yours is drafted.

1. Select **Record a journey**. The page asks what you call the application, and how its users sign in. A terminal opens and shows what the recorder does. Leave it open.
2. The recorder's control window opens. In **Role**, write who you are in one word, for example `manager`. Select **Start role**.
3. The application opens in a browser window of its own. With a run profile, CodeLead starts the application first.
4. In the control window, in **Journey**, write what you will do, for example `create an order`. Select **Start journey**.
5. Do it in the application's window, as people do. Then select **End journey**. For another journey, do steps 4 and 5 again.
6. Select **Finish session**, then **Yes, finish the session**. Do this before you close the control window: closing it first does not end the session.
7. Select **Draft journeys** in the control window, under **Actions on the recording**. The rebuild reads only drafted recordings. A draft calls no model.
8. Select **Close this window**. CodeLead then stops the application that it started.
9. When the journeys that you need are recorded and drafted, select **Continue**. It runs `codelead modernize continue`.

The recordings appear in the step's list as you make them. A click opens the recording page. To draft a recording later, right-click its row in the [Analyst view](analyst-view.md) and select **Draft from a recording**. With an extension before 0.7.47, open the row and right-click its `recording.json`.

With an extension before 0.7.48, the step has one button, **Continue**. Start the recorder from the Analyst view: select **+**, then **Record a journey**.

When no person recorded a journey, **Continue** asks first: `No journey was recorded by a person. What should Continue do?` The answers are **Do not continue** (recommended) and **Go on without recordings**. See [No recording at all](../cli/codelead-modernize-continue.md#no-recording-at-all).

When a recording is not drafted, **Continue** asks one question before it goes on. For example: `2 of 3 recordings are not drafted. What should Continue do?` The answers are **Draft them now and continue** (recommended), **Continue without them** and **Do not continue**. See [A recording that is not drafted](../cli/codelead-modernize-continue.md#a-recording-that-is-not-drafted).

When a recording signs in another way than CodeLead's journeys, **Continue** asks too: `Journeys are left out, because a recording signs in another way. What should Continue do?` The step says how many, and what to do. CodeLead compares the sign-ins again before it makes the rebuild, and can ask there. **Go back to the Recordings step** on that card opens this step again. The stages done since are not run again. See [A recording that signs in another way](../cli/codelead-modernize-continue.md#a-recording-that-signs-in-another-way).

What the step shows depends on the version of the extension:

- **0.7.49 or later**: the step and the card before the rebuild say how the journeys sign in and what would be left out. **Go back to the Recordings step** opens this step, and the later step reads **after Recordings**. The recorder's question says how the code's journeys sign in.
- **0.7.48 or later**: also, a recording with nothing in it is ignored, and the step says so. A step that you open again with **Run this stage again…** stays open.
- **0.7.47 or later**: the step names the recordings that are not drafted, as the folder is now. The question of **Continue** is inside the step. When the step is done, it says how many recordings the rebuild reads, and names each one that it does not read.
- **Earlier**: the question is at the top of the page. After **Do not continue**, the step names the recordings as they were when Continue last ran, with that time. The list does not change when you draft one. Select **Continue** again, and CodeLead reads the folder again.

See [Record a journey](../analyst/record-a-journey.md).

### 4. Your answers

![The step Your answers, waiting for you. Two read-only rows show Rebuild folder ../store-rebuild and Template dotnet-next-shadcn. The program's reason names the two answers. The fields Identity and Database follow, then Save.](../media/extension/modernize-wizard-answers.png)

"The program supplies the rebuild folder and template. Choose how the rebuilt application handles accounts and data."

- **Rebuild folder** and **Template** are read only. The program fills them: `../<folder>-rebuild` and `dotnet-next-shadcn` by default.
- **Identity**: **Keep** keeps the old application's accounts. **Drop** drops the sign-in. With **Keep**, no part of the rebuild's plan builds the directory that checks a password outside Development and the tests. The plan says so in a note, and a person adds it. See [The rebuild](../modernization/rebuild.md#the-manifest).
- **Database**: a list. It holds `sample-seed`, and the names of the connection strings that CodeLead found in the old application. Under the list, the page says what each choice does. With `sample-seed`, the new API starts on a sample database that it makes and fills itself; the old database is not used or changed. With a connection's name, the new API reads the database through that connection string, which you give it yourself; CodeLead copies no connection string.
- **Stronger model**, in approve mode: `source` (the old application's repair model, when it has one), `none`, or `<provider>:<model>`. See [The stronger model](#the-stronger-model). It is a setting of Build and verify, so it is answered in a command of its own: `codelead modernize answer rebuildStronger=<value>`.
- **Save** runs `codelead modernize answer identity=<keep|drop> database=<name>`, then `codelead modernize next`.

The program's own words say what each answer does, so you need nothing from outside the page. They are on the answer's way, in `needsValue.words` of the state file:

- **`keep`**: the new API keeps the old application's accounts and signs users in with ASP.NET Core Identity over the old user tables. **`drop`**: the rebuild has no sign-in, and the old application's account features are dropped from its plan.
- **`sample-seed`**: the new API starts on a SQLite sample database that it makes and seeds at start-up. The database file is never committed. Before every journey of the walk, the seed is put back. The old application's database is not used or changed. The sample database needs a schema script and a seed script. The words say which case you are in, before you choose:
  - The old application keeps SQL scripts. The words then say that CodeLead copies them into the rebuild, and name them: "(it found `Database/schema.sql` and `Database/seed.sql`)".
  - It keeps none, as an application whose data Entity Framework made. The words then say that CodeLead writes the scripts itself, from the schema read from its code: "(4 tables, made-up rows)". CodeLead shows you what it made, and asks your yes before the rebuild uses them. You can give your own. See [The sample database's scripts](#the-sample-databases-scripts).
- **A connection name**: the new API reads the database through the connection string of that name. You give the connection string to the new API in the rebuild's environment or its user secrets. CodeLead copies no connection string, and none is written in the repository.

CodeLead offers the connection names that it found in the old application's `Web.config`, `App.config` or `appsettings.json` as the answer's choices (`needsValue.choices`), with `sample-seed` first. Only the names reach the state file, never a connection string. For example, the choices `sample-seed`, `AuditDb`, `PantryDb`. When it finds none, the answer has no choices, and you type the name.

The step stays **pending** until the program asks for the answers, then says **waiting for you**, and **done** once they are recorded. See [The answers](../modernization/the-program.md#the-answers).

### 5. Rebuild

The step says `The program runs the remaining stages in order and stops when it needs your answer.` It tells you to follow the output in **CodeLead: modernize**. It lists the stages, each with its status, its time, its outputs, its evidence records and its command:

- **Pin the contracts** (`pins`). See [Pins](../modernization/pins.md).
- **Transform in place** (`in-place`). See [Transforms](../modernization/transforms.md).
- **Extract the model** (`model`). See [The System Model](../modernization/system-model.md).
- **Initialize the rebuild** (`rebuild-init`). The rebuild gets the model settings of the old application, and the stage says so in one line: `Models: as in webapp (7 roles; keys by the same variable names)`. See [`codelead rebuild init`](../cli/codelead-rebuild-init.md#the-models).
- **Build and verify** (`rebuild`). See [The rebuild](../modernization/rebuild.md). When **Initialize the rebuild** is done, this row has the link **See the dependencies**. It opens [the dependencies page](dependency-view.md), which shows what each part needs before it is built.

A click on an evidence id opens the record's page. When `.codelead/rebuild-report.html` exists in the project's folder, the step shows the rebuild report under the list.

While **Build and verify** runs, its card shows the run's progress, from the state file's `progress` (see [Modernization state file](../reference/modernization-state-file.md#a-rebuild-runs-progress)). The program writes it when a part starts, at each step inside it, and when a part's session ends:

- the part in work, what the run does in it now, and since when, such as `Walking the application: journey 3 of 12`;
- the parts: accepted, taken and the total with work left when the run started;
- the parts that were parked, each with its reason;
- the model calls, the sessions and the cost;
- what waits on a person, each with its button, such as **Reopen shell:menu** (it asks for your reason, then runs [`codelead modernize reopen`](../cli/codelead-modernize-reopen.md));
- a link to the run's live report.

After **Stop**, the card says that the run is stopping. The run finishes the model call in flight and checks what it made, then ends. No further paid call starts, inside the part in work too: no repair round, no try on the stronger model, no turn of an intervention. The stage is shown stopped once the run has ended it. See [What a part stopped inside looks like](../cli/codelead-rebuild-run.md#what-a-part-stopped-inside-looks-like).

**After the run has ended**, the stage still has work to do. It walks the journeys one last time, compares the rebuild with the old application, writes the report, and reads the plan again. This can take minutes. The card then reads `The run has ended.`, with the run's own reason, and says what the stage is doing now. For example: `Walking the journeys, 12 of 40`. The chip reads `final checks`, and no part is shown as in work.

**Stop** in this phase lets the final checks and the report finish. Then it stops the program, before any further stage starts. No paid work can start during these checks. A click on an older view of the page starts nothing: the page says `The rebuild run has ended. Wait for the final checks to finish.` See [`afterRun` in the state file](../reference/modernization-state-file.md#a-rebuild-runs-progress).

![The step Rebuild while the stage makes its final checks. The chip of Build and verify reads final checks. A card says The run has ended. Five parts in a row were not built. Under it: Walking the journeys, 12 of 40, updated just now. A Stop button follows, with the words Stop lets the final checks and report finish, then stops the program. No paid work can start during these checks. Below, the plan's bar shows 9 of 69 parts accepted in all.](../media/extension/modernize-wizard-final-checks.png)

#### Build and verify's limits

The parts and hours limits tell **Build and verify** when to stop. The cost limit tells it when to stop spending. You can set the limits on the page.

- **Before each run**, in approve mode, the question "Start Build and verify now?" shows the limits. It names the compose model, whether its calls are paid, and the matching sample that supplies the pace. Only parts from matching compose and stronger models supply the estimate. Below 3 matching parts, it says `not enough parts on this model yet to estimate`. Time and cost recommendations then stay absent. In unattended mode, the stage's first line names the limits.
- **Each limit** shows its value, the value CodeLead recommends and why, and what a change does, leaves and loses. **Use the recommended limits** applies the available recommendations. Before reducing a limit, the panel shows its current and proposed values. Select **Apply these reductions** to proceed or **Keep my limits** to cancel. Unknown time and cost recommendations leave your entries intact. Changing the stronger model hides earlier estimates until you save the choice.
- **Run until the plan is finished** takes away the limits on parts and time. It shows its warning first, and you tick its box.
- **Free work continues when the cost limit is reached.** CodeLead can judge parts again, finish saved checks and use local models. To start with free work only, [set `rebuildCost=0` from the terminal](../cli/codelead-modernize-answer.md#set-build-and-verifys-limits). The run names the next paid step when only paid work remains. Start another run to spend again.
- **Cost stays apart.** A local model's calls never count. **No limit on cost** is a choice of its own, with its own warning and box. It is never the default. When every model is local, the card says so, and shows no cost limit.
- **The whole plan comes first.** A second run never reads as a start from zero: `9 of 69 parts accepted and finished · this run: 0 so far · 60 left (1 parked, 38 wait on a part)`. Then every run's time and cost: `All runs: 3, 9 h 12 min, $3.41 · this run: 14 min, $0.06`.
- **While it runs**, the card shows how far each limit is: `11 of 12 parts of this run · 4 h 37 min of 8 h · $1.18 of $20`, and the estimate: `57 parts left, about 24 hours at this pace`.
- **At 80 percent** of the cost or the time limit, the card warns you, with **Raise the limit**.
- **A change while it runs** counts from the next part. The part in work finishes as it is.

The numbers of a new rebuild: all parts, 8 hours, $20 in paid calls. A rebuild made by an earlier CodeLead keeps its numbers.

The panel shows the stronger model too, and you change it there. See [The stronger model](#the-stronger-model).

When a limit stops the run, the card says which one, and gives the ways on as buttons:

- **Stop building: go on with what is built.** It is the safe one.
- **One recommended way.** After a parts or a time limit, it is the reopen that moves the plan most. Else it is **Go on with the same limits**. After a cost limit, it is **Go on with other limits…**.
- **Go on with other limits…** opens the limits panel, then runs the stage.
- The reopens of the parts that wait on you, then **Skip this stage**. The page folds these under the others.

The ways that set limits (**Go on with other limits…**, **Go on with no limit on cost**) need the extension that ships with this CodeLead. An older extension shows them, but cannot run them. Their words still say what each one costs.

After 5 parts in a row that were not built, no way is recommended: running again now will likely fail the same way. The card says so, and lists those parts apart from the parts that wait on you. Look at the parts first.

When a model's provider limits its calls, times out or is busy, the run waits and tries the same part again. Nothing is lost while it waits. The card says so. Only when the wait runs out (60 minutes) does the run stop.

A model can refuse its calls for good: a key refused, no credit, a model not found or not loaded. When it does so for two parts in a row, the run stops. The card names the model and quotes the provider's own words. No way is recommended: load the model, or check the provider's key and credit. Then press **Try again**.

When a model server does not answer, **Try again** is the recommended way. It checks the server first. If the server still does not answer, nothing runs, and a card names it.

When the plan's blockers hold every part, the card says the blocker first, in its own words. No way is recommended: a reopen moves nothing while a blocker stands.

#### When Build and verify waits for you

Each time Build and verify ends with the plan not finished, its card reads the same way:

1. **Where it stands, in one line.** For example: `9 of 69 parts built and accepted. The run stopped at its limit of 12 parts.`
2. **Why it waits on you, in one sentence.** For example: `38 parts wait on one part that is parked: the shell's menu.`
3. **The parts that wait on you, as rows.** Each row says why in plain words, and how many parts wait on it. The ids and the machine's words are behind **Details**. A row that needs another part first says `Do this after <title>: it needs it.`
4. **One recommended way, with the count.** For example: **Reopen the shell's menu, then build what is ready**, `38 parts wait on it.`

A reopen that will likely end the same way is never the recommended way. The card says why, and what would change that.

Two more stops guard a run of a day or more. Each has its own card:

- 5 parts in a row that are not built;
- a model server that does not answer for 60 minutes.

In unattended mode, a run can reach only its parts limit, with its cost and time under 80 percent of theirs. Then it goes on by itself, and its line says so.

A closed fold names the other numbers the run uses:

- the repair rounds of one try;
- the tries that park a part;
- the parts in a row;
- the wait for a model server.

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

A restart of the machine or a power loss can end a stage's process before the stage ends. The page then shows the stage as **interrupted**, not running. Nothing is running.

A closed VS Code window does not end a run that the page started. The run goes on:

- In **Approve each landing**, it waits at its next question. Waiting costs nothing.
- In **Run unattended**, it works on, within its limits. It can make paid calls.

Open the window again to see the run and to answer it. To stop it, select **Stop** on the page, or run [`codelead modernize stop`](../cli/codelead-modernize-stop.md) in the folder.

The stage's card has two buttons:

- **Retry**: runs the stage again. What it finished before is kept.
- **Skip this stage…**: goes past the stage, with your reason. See [Skip a stage](#skip-a-stage).

There is no **Stop**, because there is nothing to stop. The other buttons of the page work as usual.

The page needs extension 0.7.18 or later.

## When a stage fails or waits

A stage that failed, or that waits for you, shows a card with a yellow border. The card shows wherever the stage is drawn: a failed **Initialize the rebuild** shows its card under step 4 and under step 5.

- The title and the reason, in the program's words, one sentence on a line.
- One button for each way to go on, each with what it does, what it leaves, and what you lose. See [The ways on a card](#the-ways-on-a-card).
- **Details**: the program's own words on how to continue, in full.

While the page is still reading what the stage needs, the place of the card says "Still reading what this stage needs…". The card comes by itself.

With a CodeLead from before the ways, the card has the older buttons instead:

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
- **Changes that belong to no landing.** The program names them. Before Pin and Transform in place, it also asks once in a run: go on, or stop. **Go on** is recommended when they are all new files that git does not track. When a tracked file is changed, no answer is recommended: the stage's patches and gate run over that change. An unattended run is never held by them: it names them in one line and goes on. Before any other stage, they are only named. CodeLead does not ask about its own lines in `.gitignore`: one line names them. When a line of yours changed in that file too, it asks.
- **The gate.** Before Pin and Transform in place, and before any model call, the gate runs once on the tree as it is. An entry that cannot start gets the three answers above, with "Nothing was changed.". An entry that fails before any change is said so, and you set it aside with a reason, or stop. No repair is offered for it. When the failure is the machine's, such as a tool of the wrong version, CodeLead says what it knows. When it knows no fix, the card carries the model's advice too. When the gate passed on this same tree before, it does not run again.
- **The program's own files.** A stop file of the rebuild that an earlier `codelead modernize stop` left is taken away, when no rebuild run is alive.
- **The rebuild's models.** Before Initialize the rebuild and Build and verify, see [The check before the rebuild's stages](#the-check-before-the-rebuilds-stages).

The program never restores, stashes, cleans or resets a file. It only names and asks.

### The check before the rebuild's stages

The rebuild is a project of its own, with its own model settings. Before **Initialize the rebuild** and **Build and verify** make or run anything, the program checks them. It never calls a model for this: it asks each model server for its list of models, as the dry run does.

**A rebuild made with CodeLead's default settings.** An earlier CodeLead made the rebuild with the defaults: every role on LM Studio on this machine. When the old application has settings of its own, the program asks one question:

"The rebuild folder (../store-rebuild) has its own model settings, and they still are the defaults (every role on lmstudio at http://localhost:1234/v1, no model named). The old application uses lab-server at http://192.0.2.10:1234/v1 (7 roles). Use the old application's model settings in the rebuild?"

| Answer | Does | Leaves | You lose |
|---|---|---|---|
| **Use the old application's model settings** (recommended) | Writes the old application's providers, roles, repair role and privacy settings into the rebuild's `.codelead/config.json`. Copies the keys' variables into the rebuild's git-ignored `.env`. Then the stage goes on. | The rest of the rebuild's configuration, the variables that its `.env` sets already, and the old application. | The rebuild's own model settings: CodeLead's defaults. |
| **Keep the rebuild's own settings** | The stage goes on with the rebuild's settings. CodeLead does not ask again. | The rebuild's `.codelead/config.json` and `.env`. | The old application's models for the rebuild. |
| **Stop here: nothing was changed** | Ends the run here, before anything is made or changed. | The rebuild's settings; the stage waits with its card. | Nothing. |

Enter gives no answer, and neither does a closed input: the stage then waits with its card. An unattended run takes the recommended answer when the rebuild's configuration is the one that CodeLead made. It says so in a line. When a person changed that file since, the program keeps it as it is, and says so. A file that a person changed is never replaced without their answer.

**When a model does not answer.** The card names the real fault, and its recommended button changes what failed:

- **The rebuild still has the defaults.** The title is "The rebuild still has CodeLead's default model settings". The reason says that the rebuild's model settings still are the defaults. Then it names the old application's provider and address. The buttons are **Skip this stage** (safe), **Use the old application's model settings** (recommended) and **Run this check again**.
- **The settings are yours, and a server does not answer.** The title is "The model server of the default role does not answer". The reason names the provider and its address. **Run this check again** "passes only once that server answers". When the old application's settings differ, **Use the old application's model settings** is there too. It is recommended when the old application's models answer.
- **A key is not set.** The title is "The key of remote-lab is not set". The reason names the variable, such as `REMOTE_LAB_KEY`, and where CodeLead looked: this run's environment, the old application's `.env` and the rebuild's `.env`. It never shows a value. Set the variable, then select **Run this check again**.
- **A remote model needs your yes.** The rebuild's runs are unattended. When a role goes to a remote provider and your privacy settings ask before each remote call, the program asks you on the page. Your yes goes into the rebuild's run profile. CodeLead never gives it for you. An unattended program waits with the button **Answer it on this page**.

The button **Use the old application's model settings** runs `codelead modernize answer rebuildModels=source`, then the stage again. See [`codelead modernize answer`](../cli/codelead-modernize-answer.md).

### The stronger model

Sometimes the first model cannot finish a part. The part parks after its tries, or its walk does not accept it after its repair rounds. A stronger model then takes it over by itself: 2 more tries, then one longer try with tools. By default that try has a $5 limit on costs CodeLead can count. When the model has no price, only the turn and time limits bound that try. Only then is the part left for you. Without a stronger model, such a part waits for you, and so does every part that needs it.

When the rebuild is set up, the program asks you once, on the page:

"Which stronger model takes over a part the first model cannot finish?"

A rebuild made by an earlier CodeLead with no stronger model gets the same question before its next run.

| Answer | Does | Leaves | You lose |
|---|---|---|---|
| **Use** the old application's repair model (recommended) | Sets the old application's repair model as the rebuild's stronger model. | The first model and the rest of the rebuild's settings. | Paid calls for those parts. Only known costs count toward the limit. A local model costs only its time. |
| **Another model…** | You choose a provider of the rebuild's settings and one of its models. CodeLead checks that the model answers. | The first model and the rest of the rebuild's settings. | Paid calls for those parts, when the model is a remote one. |
| **No stronger model** | The run uses the first model only. CodeLead does not ask again. | The rebuild's settings as they are. | A part that the first model cannot finish waits for you, and so does every part that needs it. |

- **The default** is the repair model of the old application's settings. Its button names the provider and the model, so taking it is one click. When the old application has no repair model, nothing is recommended, and the card says why. When its repair model has the same name as the first model, on any provider, nothing is recommended either. Its button then says `(the same model as the first)`.
- **A paid model** is said so. The card names the run's cost limit. Once counted costs reach it, only free work continues. If CodeLead has no price for a model, the run warns you before Start. With a positive cost limit, the run stops after the first part with a paid call whose cost is unknown. Choose a model CodeLead can price, or run with no cost limit.
- **Never a key.** **Another model…** offers the providers that the settings already hold, with their key's state. When a key is not set, the card links to the Settings page. CodeLead then copies the key into the rebuild's git-ignored `.env`. No value is shown.
- **The models to choose from.** Before the question, and before Build and verify's start question, CodeLead asks each provider for its list of models. It asks only a provider that needs no key, or whose key is set, and waits at most 15 seconds for each. The field then offers those models. When a provider gives no list, its line says so.
- **With nobody to ask**, an unattended program takes the old application's repair model only on two conditions. First, the rebuild already calls it for its repair rounds, or it is local. Second, a cost limit is set, or it is local. Otherwise the rebuild has no stronger model, and one line says why. The stage is never held by it.
- **When the stronger model does not answer**, the stage goes on without it, and one line says so. The run says the same: the stronger model is off for that run, and the next run checks it again.
- **You can change it** with the limits, on Build and verify's card. A change counts from the next part.

Some causes are never the part's:

- changes in the rebuild folder that CodeLead has no record of making;
- commits that fail, or are off;
- a busy provider, or a model that refuses its calls.

Such a cause never uses up the stronger model's tries, and never writes an ask about the part. The part stays on its model, and its cause's own card or wait covers it. Once the cause is gone, the run takes the part again on the same model. The next run does the same, whatever ended the run before.

An intervention that a provider cuts short has spent what it used. The run takes it again once. If it is cut short again, the part is set aside for that run, and one line says why. The next run takes the same intervention again, or you take it from its card.

When a rebuild gets a stronger model, its parts that landed with their repair rounds unused go to the stronger model first. The run says how many in one line, before it starts. For example: `3 parts that landed with repair rounds unused are now taken by the stronger model first.`

While a part is on the stronger model, the running card says so. For example: `On the stronger model (remote-provider big-model): it parked on the first model.`

The card also shows the calls and the cost of each model: the first model, the stronger model and the intervention. A local model that reports no cost says `no charge`, and a model that made no call says `not used`. Beside the cost limit, the card shows what the run paid, and the stronger model's share of it, such as `of which the stronger model: $2.28`.

When the stronger model you chose does not answer, a parked part's card does not offer it again. Its advice says that the stronger model does not answer now, and that the next run checks it again.

### The rebuild's own ground

The program checks these things of the rebuild itself. It checks them at the end of **Initialize the rebuild**, and again before **Build and verify** makes any model call. A rebuild that cannot succeed is not run for hours.

1. **The rebuild's own changes are committed.** An older run could leave its landings uncommitted. The program commits them first, their files alone, and says so in one line. A change CodeLead has no record of making, such as an edit of yours, is never committed on its own. CodeLead checks a finished part again only on code that is saved in a commit. So the program asks you one question about it. It names ten files at most, each with what CodeLead knows of it. When there are more, a line counts the others and names the git command that shows them all. The question has three buttons:

   | Button | What it does | What it leaves | What you lose |
   |---|---|---|---|
   | **Leave them as they are** | The stage goes on over them. | These changes, uncommitted. | A part that the run would check again waits until they are committed or gone. Your choice stays until one of these files changes. If a part later changes one of these files, these changes go into that part's commit; the run names the file when it does. |
   | **Commit them as they are** (recommended) | Commits exactly these files, in one commit, then the stage goes on. | Every other file as it is. | Nothing: the files stay as they are. |
   | **Stop here: nothing was changed** | Ends the run before any model call. | Nothing is changed. The stage waits with its card. | |

   **Commit them as they are** also records who accepted each saved file, when, and its exact content. This lets an older landing be checked even when its original checkpoint omitted that file. CodeLead describes it as accepted content, never as proof that the old content was unchanged. Editing an accepted file raises a new question about that file.

   For an older answer whose accepted content cannot be proven, the part offers **Judge it as it stands** beside **Reopen**. Review its file facts first. Judgement records your acceptance of those committed files and checks them without composing the part again. A change since the ask requires a fresh question. While a run continues, it takes the answer at its next part. After it ends, the choice starts Build and verify.

   **Leave them as they are** is kept across runs until one of those files changes. Each file is listed with its status, modification time and the record naming it, or that no record does. An answer you gave on the card, and that no run has taken yet, is not asked again either. An unattended program does not ask here. It leaves them as they are, and says so in one line. When a part waits on them later, the run asks you once, on the card of **Build and verify**. Its ways are the same, with **Stop the run** in place of **Stop here**. It takes your answer at its next part.

   When the run cannot save its work as a commit, or is set not to, the card asks you too. Its first button is **Let the run go on** (recommended): nothing changes, and those parts wait for the next run. See [A part set aside](../cli/codelead-rebuild-run.md#a-part-set-aside).

2. **The sample database's scripts**, with `database=sample-seed`. See [The sample database's scripts](#the-sample-databases-scripts).
3. **No part waits on what only a person can give.** For example, 20 endpoints need the part `data-access`. It is blocked: the old database is SQL Server, and a sample database is a SQLite file. The program asks one question, with two answers: **Build the parts that do not wait on it**, or **Stop here: nothing is built**. The first answer is kept as `blockedParts=go-on`.
4. **The walk's reset runs.** The program runs the reset once, the same command that the walk runs before every journey. A reset that hangs is tried again first, up to three times. See [reset](../reference/run-profile.md#reset). When it fails, the stage waits. The card's title is "The rebuild cannot be judged". Its reason says what happened in plain words. The reset's command, its setting and its own last lines are under Details. For example:

```output
The reset that runs before each journey failed: it ended with an error. Its own words are under Details. No walk can run, so no part could be accepted. Nothing was built.
```

After a run that built parts, the card says first what that run built, and names the run by its times. "Nothing was built" becomes "Nothing more was built". For example:

```output
2 parts accepted and 1 landed in the last run (12-12 06:26Z to 20:24Z), over 14 h 2 min. Then: the reset that runs before each journey did not finish: it was stopped after 120 seconds, 3 times. Its own words are under Details. No walk can run, so no part could be accepted. Nothing more was built: this check stops before any model call.
```

The card of that run stays on the stage. Its `run` key says which run it is about. The parts that the run left waiting for you are rows of this card, each with its **Reopen** button under **More**. They are never cards of their own above it.

A reset that was stopped for taking too long most often passes the next time. Then **Run the reset again** is recommended: it makes no model call, so nothing is lost by trying. A reset that ended with its own error has no recommended way: its words, under Details, say what to put right.

A run that finds out later that no walk can run stops at once, with what it built kept. Its card is titled "The rebuild run stopped: no walk can run". See [The rebuild](../modernization/rebuild.md#when-no-walk-can-run).

5. **The dependency list is approved**, before Build and verify only, and only when the rebuild's manifest holds `run.dependencies.approval: "required"`. [`codelead rebuild init`](../cli/codelead-rebuild-init.md) writes it for every new rebuild. The list says what each part needs before it can be built. See [`codelead rebuild dependencies`](../cli/codelead-rebuild-dependencies.md). To read, change and approve the list in VS Code, use [the dependencies page](dependency-view.md).
   - **Approved, and unchanged since:** one line says so.
   - **Not approved, or changed since,** in approve mode: one question, on the page. It says how many dependencies, between how many parts. When the list changed, it says only what changed: each added and removed dependency in one sentence, ten at most, then "and N more". It names what to look at first, five at most, and the command that shows the whole tree. For example:

     "The rebuild's dependency list is not approved. Approve it (14 dependencies between 14 parts)? The build follows it: each part is built after what it needs."

     **Approve the list** writes the approval in your name, with the list as approved, and the stage goes on. **Stop here: I change the list first** ends the stage before any model call. Its card's ways: **Approve the list as it is**, **Ask me again**, or skip the stage.
   - **Unattended:** nothing is asked. With the setting `approveUnattended` on, the run approves the list by itself, and its notes and its summary say so. Off (the default), the stage waits before any model call. Its card has both ways out:
     - **Approve the list as it is**: the answer `rebuildDependencies=approve:<hash>`, for the list that the card shows;
     - **Let a run nobody attends approve it by itself**: the answer `rebuildApproveUnattended=on`.

   A rebuild made before approvals existed has no such key: this check asks nothing.

### The sample database's scripts

An old application whose data Entity Framework made often keeps no SQL script. Its data are in database files, such as LocalDB `.mdf` files. Then CodeLead writes the two scripts itself, with no model and no database:

- **`schema.sql`**: a `CREATE TABLE` for each table of the schema read from the code (`docs/codelead/rebuild/schema.json` of the old application), in SQLite's words.
- **`seed.sql`**: made-up rows, five for each table, written as [`codelead seed`](../cli/codelead-seed.md) writes them. No real row is ever copied.

It shows what it made, and what it only inferred, then asks one question:

"The old application keeps no SQL script for its database (sample-seed needs one to make the sample database). CodeLead wrote them from the schema read from its code. Use them for the rebuild's sample database?"

| Answer | Does | Leaves | You lose |
|---|---|---|---|
| **Use these scripts** (recommended) | Puts the two scripts in the API project's `SampleSeed` folder, with a note that CodeLead wrote them, and commits them alone. The stage goes on. | The old application. The scripts are yours to change later. | Nothing of the old data: the rows are made up, and what was inferred is not confirmed against a real database. |
| **Use the rows of the pins' copy instead** | Only when the pins stage kept a SQLite copy of the old database. CodeLead's schema, and the copy's rows in `SampleSeed/seed.local.sql`, which is git-ignored and never committed. | The pins' copy and the old application. | A seed that a clone of the rebuild has: the rows stay on this machine. |
| **I will give the scripts myself** | Writes nothing into the rebuild's code. The stage waits until `SampleSeed/schema.sql` and `SampleSeed/seed.sql` are there. Then CodeLead takes them as they are, with its note beside them. | CodeLead's drafts in the rebuild's `.codelead/sample-seed` folder, to start from. | The rebuild waits until the scripts are there. |
| **Use a connection instead** | Records `database=<name>`. The new API reads the connection string of that name, which you give the rebuild yourself. | The old database is used: make it a copy, never the one people work in. | The sample database that CodeLead puts back before every journey. |
| **Stop here: nothing is changed** | Ends the run here. | The drafts; the stage waits with its card. | Nothing. |

Enter gives no answer, and neither does a closed input: the stage then waits with a card that has the same choices as buttons. An unattended program uses CodeLead's scripts, because they hold made-up rows only, and says so in one line.

The pins stage may have kept a LocalDB copy of the old database (`.mdf`). Then the question says so. Only SQL Server's own engine can read that file, and CodeLead does not run it. So the seed is the made-up one.

### Words that an earlier CodeLead stored

A stage's card keeps the words of the CodeLead that wrote it. After you update CodeLead, a stage that waits or failed can still show the words of the earlier one. The program marks them: each stored problem keeps the build that wrote it, `problem.by`. When it is not the installed build, `codelead modernize status` says so under the problem:

<!-- described, not captured -->
```output
These words are from an earlier CodeLead: run the stage again to see what it needs now (codelead modernize run model).
```

In `--json`, the stage has `problemFrom: "earlier"`. See [`codelead modernize status`](../cli/codelead-modernize-status.md).

The page does not show such words as today's truth. The card's title is "These words are from an earlier CodeLead". Its recommended button is **See what this stage needs now**. It runs the stage again with the installed CodeLead. The earlier words stay behind **Details: the earlier words**.

### Skip a stage

A stage that failed or waits for you can be skipped, except the recordings. Skip it when the cause cannot be fixed now, and the program must go on without it.

1. Select **Skip this stage…**. A field opens: **Reason for skipping <stage>**.
2. Type why. The reason is required. Without it, the page says "Say why this stage is skipped: the audit pack keeps the reason".
3. Select **Skip stage**. It runs `codelead modernize skip <stage> --reason '<your reason>'`. The line under the button shows it, quoted for your shell.

![The failed stage Build and verify, with its problem card, Retry and Stop. Below them, Skip this stage is open. The field Reason for skipping Build and verify holds a reason: the acceptance server is unavailable, and the team will verify it later. The Skip stage button follows, with the same command by hand.](../media/extension/wizard-skip-reason.jpg)

The skipped stage then shows a muted line: "Skipped by you on <date>: <reason>". The skip does not run the next stage. When a stage is skipped, stages are pending, and no stage failed or waits, a separate **Continue** button appears under the steps. It runs `codelead modernize next`. See [`codelead modernize skip`](../cli/codelead-modernize-skip.md).

### Security decisions

The Upgrade in place stage can wait on security findings whose fix changes who may do what. CodeLead writes each such finding into the state file as a **row** of the card (`details.security.findings`), with what you decided and the choices left. See [A stage's card details](../reference/modernization-state-file.md#a-stages-card-details).

**What the page shows, with an extension that reads the rows.** Each finding is a row: its id, its title, its file and line. Each row says its state: waits for you, waived, to fix, or left open. **Decide…** on a row opens its buttons, each with what it does, what it leaves and what you lose. **Change…** opens them again for a row that you decided:

| Button on the row | What happens | The command it runs |
|---|---|---|
| **Waive with a reason** | A text field asks for your reason. The finding stays as it is. The stage never changes it, and the audit pack lists it as waived with your reason. | `codelead modernize waive <id> --reason <your reason>` |
| **Fix this one on purpose** | The stage's next run fixes it (a model call). In approve mode, the landing asks you first. | `codelead modernize answer securityFix=<id>` |
| **Leave this one open** | The finding stays as it is. The audit pack lists it as open. | `codelead modernize answer securityOpen=<id>` |

After a choice, the row says it: `Waived: <your reason>`, `Will be fixed at the next run` or `Left open`. It keeps the other choices, so that you can change your mind until the stage runs. A waived row, and a row whose fix landed, have no buttons. Nothing runs when you press a row's button: the stage runs once, with all your decisions.

Under the rows, the card's own ways (`problem.ways`) decide the findings left at once:

- **Leave them open** records `security=fix-none`, then runs the stage again. It is the safe way. But when a row is marked fix, that run makes a model call. Then **Skip this stage** is the safe way.
- **Fix them on purpose** records `security=fix-all`, then runs the stage again.
- Once some rows are decided, the two buttons say **Leave the other 5 open** and **Fix the other 5 on purpose**. A row's own decision wins over them.
- **Skip this stage** comes last, or first when it is the safe way.

When every row has a decision, the card's title is `Every security decision is made: the stage goes on at its next run`, and the recommended way on is **Go on with your decisions**. It runs `codelead modernize run in-place`. **Skip this stage…** stays beside it. The card has no plain **Retry** while a finding waits: a run could only wait again.

**With an older page.** An extension that does not read the rows shows the card's words. The way out has the long form: each finding by id, title, file and line. With an older CodeLead, the card keeps the program's full explanation, and lists each finding with two lines for the chat:

- `/modernize --waive <finding> --reason <why>`: waive it, with your reason.
- `/modernize --transform S --security <finding>`: fix it on purpose.

Each line has two buttons. **Copy** copies the line. **Open the chat** puts the line in the chat's message box, and does not send it: you complete the reason, then send it yourself.

On that older page, three plain answers follow, each with its command by hand:

| Button | What the stage does then | The command |
|---|---|---|
| **I decided each one** | It leaves each finding as you decided: waived with its reason, or fixed on purpose. | `codelead modernize answer security=decided` |
| **Fix them all** | It fixes every open decision finding on purpose, never a waived one. | `codelead modernize answer security=fix-all` |
| **Leave them open** | It leaves them open. Waive each with its reason, so that the audit pack says why. | `codelead modernize answer security=fix-none` |

The card has no **Retry** while the findings wait. Once one of the three answers is recorded, **Run the stage again** appears. See [Waive a security finding](../how-to/waive-a-security-finding.md).

The picture below shows that older page.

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
| "Reading the licence…" (in the CodeLead sections of the side bar) | CodeLead has not answered yet which plan this folder has. The sections show the plan of the last good read meanwhile, with its date. They never show the free view because CodeLead was slow. | Nothing. The read is tried again by itself. |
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


## Run a finished stage again

A done stage shows a small **Run this stage again…** button. Choosing it opens CodeLead's description of what it does, keeps and changes, once. Tick its box to enable the run; **Cancel** closes it. Only one rerun confirmation stays open. Running it preserves later stages' saved state and returns the program to its previous position. Afterward the end line says what changed. The model stage counts new, changed and removed features; other stages compare their output. Different builds are named: **Made by CodeLead <stamp>; this CodeLead is <stamp>**. An unstamped output says **Made before CodeLead recorded which build made it**. Neither line asks for a rerun or claims what would differ. Completed-stage actions stay secondary; the program’s next action, such as **Retry**, keeps the primary button.

The stage needing your attention comes first in the open group. Finished stages stay compact; choose a stage's title to read its output stamp, summary and files.

The pins row offers **Bring the narration up to date** when project units are missing from the narration. It shows one line; **What it does** opens the remaining detail. It reads only what is missing, shows the plan and result, and makes no pins. Existing narration, established facts and later stages stay in place. A problem card offers the earlier stage it needs directly. Examples include a duplicate route or a sample database without an extracted schema. All these words and commands come from CodeLead.
