---
title: /create-app
description: Plan a new app from a request, and build it step by step or without stopping, optionally from a template.
kind: reference
area: chat-commands
date: 2026-12-19
---

# /create-app

**Applies to:** CodeLead 0.1 and later

## Name

`/create-app` - Plans a new app from a request, and can build every step of the plan without stopping.

## Synopsis

```console
/create-app --plan <REQUEST>
/create-app --auto <REQUEST>
/create-app --auto-after-plan <REQUEST>
/create-app --from-clipboard --plan
/create-app --template <TEMPLATE> --auto <REQUEST>
/create-app --default-template --auto <REQUEST>
/create-app --no-default-template --auto <REQUEST>
/create-app --keep-files --auto <REQUEST>
/create-app --no-keep-files --auto <REQUEST>
/create-app --keep-files --copy-data-files --auto <REQUEST>
/create-app --no-copy-data-files --auto <REQUEST>
/create-app --start-over --plan <REQUEST>
```

## Description

`/create-app` starts a new app in an empty folder. The folder may also hold a few files of yours, such as a data file that your request names. See [A folder that holds your files](#a-folder-that-holds-your-files). A model reads your request and writes two things. The project specification says what the app does: its features, data and screens. The execution plan lists the steps that build it. See [Tutorial: build a new app, step by step](../tutorials/build-a-new-app.md).

The session shows four steps as it plans your app. It starts with `Analyzing request`, asks clarifying questions, then shows `Project specification generated` and `Execution plan generated`.

If a field in the plan breaks the required format, CodeLead lists every problem and asks the planner for one correction. Each problem shows the field, what it expects and what the planner supplied. A corrected plan still goes through the quality checks.

For a new app without a template, setup, installation and validation commands all run in the project root. If the planner keeps putting commands in a subfolder, ask for one package at the project root. Later steps can put the server and web files in separate folders. You can also answer yes to the default template when starting an automated build.

What happens next depends on the option:

- `--plan` stops after the plan. You read it with [`/plan --show`](plan.md) and [`/spec`](spec.md), approve it with `/plan --approve`, then build one step at a time with [`/build-step`](build-step.md).
- `--auto` plans and builds every step without stopping. CodeLead gives each question its recommended answer, and a no is included. The gates still run at every step.
- `--auto-after-plan` asks you the plan's questions, shows the plan, and asks `Start the automated build from this plan?`. A yes builds every step without stopping.

Each step is a patch that passes the patch check and the step's validation before the next step starts. When every step is done, the session says `Automated build completed: all plan steps are done.`

A folder that already holds a build in progress is continued, not planned again. The same request as plain words in the chat continues it too. See [Send the request again](#send-the-request-again). Use `--start-over` to plan anew.

### The CodeLead default template

With `--auto` or `--auto-after-plan`, and no `--template`, CodeLead asks one more question before the plan:

```output
The CodeLead default template: the app is built in verified increments, on a fixed app shell, with one design direction for every screen.
It suits an app with several pages. A small game or a single screen often starts better without it.
Use the CodeLead default template? [y/N]
```

- **No** is the recommended answer, and Enter gives it. CodeLead plans and builds in steps, as described above.
- **Yes** builds the app in increments, on a fixed app shell. The request runs as an increment build, as with [`/build-incremental`](build-incremental.md). The first increment is a fixed app shell, which CodeLead writes without a model call. The planner also writes a design direction: one paragraph that names the app's visual system. Every increment then builds to it.

An increment is a slice of the app that works on its own. CodeLead verifies each one and commits it. See [New apps](../concepts/new-apps.md).

`--default-template` answers yes ahead, and `--no-default-template` answers no ahead. Then CodeLead does not ask. CodeLead also does not ask when nobody is there to answer, for example with commands piped into the session. Then it builds in steps, as before.

> [!TIP]
> **For experienced users:** the template turns on two switches for this one build: `CODELEAD_SKELETON=deterministic` and `CODELEAD_DESIGN_DIRECTION=1`. CodeLead does not change your environment. When your environment already sets one of them, its value is kept, and CodeLead says so.

### A folder that holds your files

Your folder may already hold files of yours, for example `readings.csv` with the data that the app shows. Before the plan, CodeLead names them and asks one question:

```output
This folder already holds: readings.csv.
A yes builds the new app in this folder and keeps them: they are moved beside the folder while the app's first files are created, then put back unchanged.
Where the new app has a file of the same name, yours stays as it is and the app's copy is kept beside it as <name>.scaffold.
Build the new app here and keep these files? [Y/n]
```

- **Yes** is the recommended answer, and Enter gives it. Your files are not changed, renamed or deleted.
- **No** stops the command before the plan. Nothing is planned, and nothing is moved.
- Suppose the new app writes a file with the name of one of yours, such as `README.md`. Your file stays as it is. The app's copy is kept beside it as `README.md.scaffold`, and the session names it.
- A yes holds for the build. When you send the same request again in the same session, CodeLead does not ask again.
- CodeLead does not count its own setup files, such as `.codelead`, `.env` and `.gitignore`. It also skips system files such as `.DS_Store`, and `.git`.

CodeLead asks only you, also when the build runs with `--auto`. With nobody there to answer, for example with commands piped into the session, CodeLead does not ask. The plan is made, and the build stops at the scaffold, before it writes a file. With the CodeLead default template, it stops before the plan. The stop names `--keep-files`. `--keep-files` answers yes ahead, and `--no-keep-files` answers no ahead. Sent again with `--keep-files`, the build keeps its plan.

A file that appears in the folder after the plan is asked about at that step, in the same run. The plan is kept.

#### What the build may do with your files

Your files are read-only for the whole build. When the build starts, CodeLead lists them, with the size and a fingerprint of each one. The session says how many:

```output
Your files are read-only for this build: 1 file. The build may read them; it never writes, replaces, moves or deletes them.
```

- The build may **read** your files. For example, the app may load the rows of `public/readings.csv`.
- The build never **writes, replaces, moves or deletes** them. This holds for every step, for repairs, and with `--auto`.
- A file inside a folder of yours is yours too, for example `data/2025/readings.csv`.
- A file is yours by its name. When you edit it while the build runs, it is still yours.

A step's plan may list one of your files as a file to create or change. Then CodeLead sends the plan back to the planner before any code is written. When a model still writes a patch that touches your file, the patch check refuses the patch. Nothing is applied, and the model is told:

```output
public/readings.csv is the person's own file, in the folder before this build: read it, never write it. Write your own file under another path.
```

The model then writes its own files, and the step goes on.

CodeLead's own repairs that run without a model follow the same rule. An example is the removal of an unused import. Such a repair leaves your file as it is and says so:

```output
Not changed: tools/convert.ts is the person's own file, in the folder before this build: read it, never write it. Write your own file under another path.
```

A clean restart of a build that stopped deletes the build's files. It keeps every folder and file that holds your files, and names them.

A build that started before this protection existed lists your files at its next step. Its older records cannot always tell your files from the build's files. So, with `--auto`, such a build also leaves alone a file that its records do not account for. An example is a note that you add while it runs:

```output
notes/todo.md is not a file this build created, and the apply question is answered automatically: an automated build never replaces or deletes it. Read it, never write it. Write your own file under another path.
```

A file that a command of such a build creates is recorded as the build's own, for example a lock file from an install.

#### A folder without git

Git keeps the earlier versions of your files. A folder without git has no such way back. So, before a patch changes or deletes a file there, CodeLead keeps the file as it was, byte for byte. The copy goes into the session's folder, under `.codeleadsessions`. CodeLead keeps each file once per build, before its first change. The session says where:

```output
No git in this folder: the old bytes of src/App.tsx are kept in <session folder>/originals before this change (copy a file back from there to undo it).
```

To undo a change, copy the file back from there. A file larger than 64 MB is not changed in a folder without git: the patch is refused. Put the folder under git first.

A folder that already holds an app is different. An app is a folder with a project file at its top, such as `package.json`, `tsconfig.json`, `vite.config.ts`, `requirements.txt` or a `.csproj` file. A new app is not built over an existing one. To change that app, use [`/implement`](implement.md). For a new app, open an empty folder.

### A data file the request names

Your request may name a file of the folder, such as `public/readings.csv` or `readings.csv`. Then CodeLead reads a sample of it. The planner and the build steps get the sample, so the app uses the real columns. CodeLead never reads the whole file, and it never changes it.

What the sample shows depends on the kind of file:

- **A table** (`.csv`, `.tsv`): its delimiter, its columns, the header and the first 5 rows, and its number of lines.
- **JSON** (`.json`, `.ndjson`, `.jsonl`): its shape, the keys of its first items and its first items. A JSON file over 1 MB is not parsed. Its first 1,000 characters are shown instead.
- **Other text** (`.txt`, `.md`, `.xml`, `.yaml`): its first 20 lines.
- **A spreadsheet, a binary file or another kind**: its name, its size and its kind only.

A sample is always bounded, and it always says that it is a sample:

- Each line is cut at 240 characters.
- The lines of one file hold at most 2,000 characters.
- The samples of one request share a bound of 6,000 characters. A file that does not fit is named with its size, and the prompt says that it was left out.
- Lines are counted for a file of at most 32 MB.

Some files are never read, only named. These are the files of CodeLead's rule for sensitive files: `.env` and `.env.*`, `id_rsa`, `id_ed25519`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.sqlite`, `*.db`, `secrets.*` and `credentials.*`. A line of a sample that looks like a key or a password is replaced by `[a line withheld: it looks like it holds a secret]`.

CodeLead reads only files inside the folder. It skips a path that leads out of the folder, and a link to a file outside it. It also skips its own setup, `node_modules`, build output and the app's own code.

For example, the folder holds `public/readings.csv` with three rows:

```console
/create-app --plan a reading log app with React, TypeScript and Vite that lists the rows of public/readings.csv
```

After your request, the planner's prompt holds this sample. In the prompt, the lines after the first one sit in a fenced block:

```output
The request names this file of the folder. A sample:
public/readings.csv: a table (comma-separated), 78 bytes, 4 lines.
Where: public/readings.csv. In a Vite app (CodeLead's usual web stack) the files of public/ are served as they are: the app would load it with fetch("/readings.csv"). Do not move or rewrite the file. It is read-only for this build: the patch check refuses any change to it.
Columns (3): time, site, value
The header and the first 3 rows (each line cut at 240 characters):
time,site,value
2026-01-01,north,4.2
2026-01-02,south,4.4
2026-01-03,east,4.6
This is a sample: every row is shown.
```

The last sentence of the `Where:` line says what the patch check does, because your file is on the build's list of your files. See [What the build may do with your files](#what-the-build-may-do-with-your-files). The first build step gets the same sample. So does every step whose words or files name the file. Once the app exists, the line is shorter: `Where: served at /readings.csv; load it with fetch("/readings.csv"). Do not move or rewrite the file.`

#### Where the app reads the file

A Vite app serves the files of its `public` folder as they are. A file at `public/readings.csv` is served at `/readings.csv`, and the model is told so.

A file elsewhere in the folder, such as `readings.csv` at the top, is not served. So before the plan, CodeLead asks once whether to put a copy in `public`:

<!-- described, not captured -->
```output
The request names a file of the folder that the app cannot load where it is: readings.csv. A web app serves only the files of its public folder.
A yes puts a copy at public/readings.csv once the app's files exist. The copy is the app's own file; yours stays where it is, unchanged.
Copy readings.csv (7.0 MB) to public/readings.csv so the app can load it? [Y/n]
```

- **Yes** is the recommended answer for files of at most 25 MB each, and Enter gives it. CodeLead makes the copy itself after the scaffold, with no model call. The session says `Copied readings.csv to public/readings.csv (7.0 MB), the app's own copy: …`.
- **No** is the recommended answer for a file over 25 MB. The copy goes into every commit and every build of the app, so make it on purpose.
- With a no, nothing is copied. The model is told that the file is not served, and where it is.
- Your file is never moved or changed. A file that `public` already holds is never written over.
- The copy is read-only too, as your file is. It joins the build's list of your files, as a copy of your file. A step's patch that writes, replaces, moves or deletes the copy is refused, and the model is told: `public/readings.csv is the copy of the person's own file readings.csv, made by CodeLead for the app to read: read it, never write it. Write your own file under another path.`

CodeLead asks only you, with the build's other questions. A yes holds for the same request sent again in the same session. With nobody there, CodeLead does not ask and makes no copy, and one line says so. `--copy-data-files` answers yes ahead, and `--no-copy-data-files` answers no ahead. Some apps are not Vite apps, and CodeLead cannot tell which folder they serve. For such an app, it makes no copy and says only where the file is.

#### The sample and a remote model

The sample is content of your project. It goes only where your project's content goes, by the rule in [Privacy and remote models](../concepts/privacy-and-remote-models.md). A remote model gets it only when remote models are allowed. When your settings ask before sending, it also waits for your yes. The increment plan reads the sample before it asks for your yes. So it gets the sample only when your yes for that model was given earlier, or is not needed. Otherwise the increment plan gets no sample, and one line says why.

> [!NOTE]
> **New to this?** Open an empty folder first, or a folder with only the files the app needs. CodeLead asks before it plans in a folder that already holds a project, and it recommends no. For a request, say what the app is for and what a person does in it: `a task manager app with a list of tasks and a done checkbox`.

> [!TIP]
> **For experienced users:** [`/build-incremental`](build-incremental.md) builds in verified increments, with a commit after each one and a run report. The `greenfield` settings of `.codelead/config.json` decide the polish and review passes on the repair model.

## Arguments

- **`<REQUEST>`**

  The app to build, in plain words.

## Options

- **`--plan`**

  Plans the app and stops. Nothing is created in the folder except the session's own files.

- **`--auto`**

  Plans the app, approves the plan and builds every step, without stopping. CodeLead gives each question its recommended answer. See [What CodeLead asks](#what-codelead-asks).

- **`--auto-after-plan`**

  Plans the app with you, then asks `Start the automated build from this plan?`. A yes builds every step without stopping.

- **`--from-clipboard`**

  Takes the request from the clipboard text. Use it with `--plan`.

- **`--template <TEMPLATE>`**

  Starts from a template: the template comes into the folder first, then the plan builds on it. A template is an npm `create` package such as `vite`, a folder such as `./my-shell`, a git address, or a name from `greenfield.templates` in the configuration. It goes before the request. See [Start a new app from a template](../tutorials/start-from-a-template.md).

- **`--default-template`**

  Answers yes ahead to `Use the CodeLead default template?`: the app is built in increments, on the fixed app shell, with the design direction. See [The CodeLead default template](#the-codelead-default-template). It goes before the request. With `--plan`, you approve the increments, as `/build-incremental` asks. It cannot go with `--template`.

- **`--no-default-template`**

  Answers no ahead: CodeLead plans and builds in steps, and does not ask.

- **`--keep-files`**

  Answers yes ahead to `Build the new app here and keep these files?`. Your files in the folder are moved beside it while the app's first files are created, and put back unchanged. Use it when nobody is there to answer, for example in a script. See [A folder that holds your files](#a-folder-that-holds-your-files).

- **`--no-keep-files`**

  Answers no ahead: in a folder that holds files of yours, the command stops before the plan. It cannot go with `--keep-files`.

- **`--copy-data-files`**

  Answers yes ahead to the copy question. A file that the request names gets a copy in `public` when the app cannot load it where it is. CodeLead makes the copy after the scaffold. Your file is not moved or changed. Use it when nobody is there to answer. See [A data file the request names](#a-data-file-the-request-names).

- **`--no-copy-data-files`**

  Answers no ahead: no copy is made, and the model is told that the file is not served. It cannot go with `--copy-data-files`.

- **`--start-over`**

  Plans anew, even when a build of this folder is in progress. Without it, CodeLead continues the build in progress.

- **`--build`**

  Not available yet. CodeLead refuses it with `/create-app --build is not available yet.`

`/create-app` alone, or with a request and no mode, is refused: `/create-app requires --plan in this version.`

## What CodeLead asks

| Question | CodeLead recommends | Enter gives |
|---|---|---|
| `Continue planning for this folder? [y/N]` (the folder holds a project) | No: "the folder holds an existing project". | No. |
| `Continue planning here? [y/N]` (a workspace or a root folder) | No: "the folder looks like a workspace or root folder". | No. |
| `Build the new app here and keep these files? [Y/n]` (the folder holds files of yours) | Yes: "they are moved beside the folder while the app's first files are created, then put back unchanged". | Yes. |
| `Copy readings.csv (7.0 MB) to public/readings.csv so the app can load it? [Y/n]` (the request names a file the app cannot load where it is) | Yes for files of at most 25 MB each: "the app cannot load the file where it is; the copy is the app's own, and yours stays unchanged". No above 25 MB, and the bracket is `[y/N]`. | The recommended answer. |
| `Use the CodeLead default template? [y/N]` (`--auto` and `--auto-after-plan`, with no `--template`) | No: "a small game or a single screen often starts better without it". | No. |
| The planner's clarifying questions, each with a default | The default. | The default. |
| `Start the automated build from this plan? [Y/n]` (`--auto-after-plan`) | Yes. | Yes. |
| ``Run `npm create <package> .` from the registry? It is not on CodeLead's trusted list.`` (`--template`) | No: "it is not on CodeLead's trusted list". | No. |
| The questions of each build step | See [`/build-step`](build-step.md). | |

With `--auto`, CodeLead answers these questions by itself:

- A question with a recommended answer gets that answer, also when it is no. For each no, CodeLead writes a line: `Automated build: answered no, as CodeLead recommends (<why>).`
- A clarifying question gets its default.
- A step that is hard to undo is not answered. The build stops at once, with the outcome `stopped`, the reason and the way out. For example: `The automated build stopped: this deletes 4 entries of the target folder, and nobody is here to answer.`
- A yes-or-no question or a choice with no recommended answer also stops the build. CodeLead does not guess.
- The template questions are the exception. CodeLead always asks you: the question about a package that is not on the trusted list, and `Use the CodeLead default template?`.
- So is `Build the new app here and keep these files?`. CodeLead asks you, also during the build. With nobody there, it does not ask, and the build stops before its first file. `--keep-files` answers it ahead.
- So is the copy question of a data file that the request names. With nobody there, CodeLead does not ask and makes no copy. `--copy-data-files` answers it ahead.

So in a folder that holds a project, or in a workspace or root folder, `--auto` takes the recommended no. The command stops with the outcome `stopped`, and nothing is planned.

Two questions of a build step get special care with `--auto`:

- `Retry scaffold command?`: CodeLead first runs the failed scaffold command once more by itself. It says `Automated build: the scaffold command failed; retrying it once.` After a second failure, it takes the recommended no, and the model writes the files.
- `Mark manual validation as passed?`: nobody confirms the manual check. CodeLead takes the recommended no, and the step's gates run and decide the step. It says `Automated build: nobody confirmed the manual validation; the step's gates ran instead.` The step's record says `manualValidation: "unconfirmed"`.

### The consent for a remote model

When a role of the build uses a remote provider, `--auto` asks you for the consent first, before the first model call. It asks once for each remote provider that the build's roles would use. It asks only when remote models are allowed and the settings ask before sending. `--auto-after-plan` asks when the automated build takes over, after your yes to the plan. A yes holds for the whole build, so no consent question comes while nobody is there. A no ends the command before it starts, with the outcome `stopped`:

<!-- described, not captured -->
```output
The automated build did not start: anthropic was not allowed (the answer was no), and the repair role uses it.
```

The way out names three choices:

- Pick a local model for that role, then send the command again.
- Once the code's owner agreed, set `CODELEAD_ALLOW_REMOTE_MODELS=1`, or `privacy.confirmBeforeSendingRepoContextToRemote` to `false`.
- Send the command again and answer `y`.

A consent that still comes up during the build stops it, with the setting that allows it. See [Privacy and remote models](../concepts/privacy-and-remote-models.md).

### When a model call of a step fails

Each step makes model calls. One call plans the step. One call writes the step's files or its patch. One call repairs the step when its validation fails.

Sometimes a model uses its whole budget on its reasoning (the text a model writes while it thinks) and writes no answer. The session then shows words such as `The model returned no response content: the model ended its answer inside its reasoning (10,219 tokens) and wrote no answer text.`

CodeLead then sends the same call once more by itself, with less reasoning: reasoning effort `low`. It says so in one line:

```output
The model wrote no answer (it used its whole budget thinking): trying once more with less reasoning.
```

- When the second call answers, the step goes on as usual.
- A call that went with effort `low` already is not sent again. The same request would give the same answer.
- Each call gets one more try at most.

When the second call fails too, the automated build stops at that step. The plan and the steps that landed are kept. For example, step 3 of a task manager app:

<!-- described, not captured -->
```output
Automated build stopped at step step-3 (Task list): the call that writes the step's files failed.
First answer: the model ended its answer inside its reasoning (10,219 tokens) and wrote no answer text.
Asked once more with less reasoning (effort low): The model returned no response content: …
Kept: the plan (14 steps) and the 2 steps that landed (step-1, step-2).
Next:
- Set CODELEAD_REASONING_EFFORT_DEEP=low, so that these calls start with less reasoning
- Or pick another model for the deep role: Settings → Model roles
- Then send the request again (Retry): the build continues at step step-3, with the plan and the landed steps kept
```

The result is `failed`, and the problem card in the chat has the same way out. The setting that the stop names is the one that reaches that call:

- `CODELEAD_REASONING_EFFORT_DEEP` for the step's files and its patch.
- `CODELEAD_REASONING_EFFORT_ARCHITECT` for the step's plan.
- `CODELEAD_REASONING_EFFORT_REPAIR` for the step's repair.

When the call went with effort `low` already, the stop names only another model. See [Environment variables](../reference/environment-variables.md#thinking-effort-and-call-budgets).

> [!TIP]
> **For experienced users:** the session log records the second call as `greenfield.build_step.less_reasoning_retry`, and the stop as `greenfield.auto.step_failed`. A stop after the plan is made is never `greenfield.plan.failed`.

### Send the request again

A build that stopped keeps its plan and the steps that landed. Send the same request again to continue it, for example with the **Retry** of the problem card. The build continues at the step that stopped.

- `/create-app --auto <REQUEST>` continues it without stopping.
- The same request as plain words continues it too. CodeLead does not ask the chat, offers no command and asks no question. It says one line, such as `A build of this folder is in progress (2 of 14 steps done): continuing it.`
- The words must be the request of the build. Spaces and line breaks do not count. Other words, such as `why did step 3 fail?`, go to the chat.
- The build continues in the mode that it had. An automated build continues without stopping. A build that you build step by step continues with the next [`/build-step`](build-step.md).
- `/create-app --start-over <REQUEST>` plans anew.

## What you see

| Outcome | Headline | The way on |
|---|---|---|
| `done` | `Project Specification created.`, with the plan summary | `Review with /plan --show`, `Approve with /plan --approve`, `Revise with /plan --revise <instruction>` |
| `done` | `Automated build completed: all plan steps are done. Run npm run dev in the target folder to open the app.` | Open the app. |
| `stopped` | `Planning stopped: the folder holds an existing project` (a no to the folder question, yours or the recommended no of `--auto`). A workspace or root folder gives `Planning stopped: the folder looks like a workspace or root folder`. | `Open or create a dedicated folder for the app, then send the request again`, `Or send the request again and answer y to plan in this folder`. With `--auto`, the second line is `Or plan in this folder on your own word: /create-app --plan <request>, and answer y`. |
| `stopped` | `Planning stopped: the folder holds files of yours (readings.csv), and you answered no to keeping them` | `Open or create an empty folder for the app, then send the request again`, `Or move those files out of the folder, then send the request again`, `Or send the request again and answer y: …` |
| `stopped` | `Scaffold stopped: the folder holds files of yours (readings.csv), and nobody is here to answer whether to keep them` (nobody there, and no `--keep-files`) | `Send the request again with --keep-files (for example /create-app --keep-files --auto <request>): …`, `Or send it where a person answers (the chat or the terminal), and answer y`, `Or move those files out of the folder, or open an empty folder, then send the request again`. Sent again, the build keeps its plan. |
| `stopped` | `Scaffold stopped: the folder holds an app (package.json)` (a yes to the folder question, then a plan that scaffolds into the folder) | `To change that app, use /implement <what to change>`, `For a new app, open an empty folder (or create one), then send the request there` |
| `stopped` | `You did not confirm the package, so nothing was run (npm create <package>)` (`--template`) | `Name the template again (/create-app --template <template> <request>) and answer y to run the package`, `Or give a template on the trusted list (vite, next-app), a folder or a git address`, `Or build without a template: /create-app <request>` |
| `stopped` | `This folder already has a build with the CodeLead default template: 2 of 4 increments verified` (the same request sent again, after a yes) | `Build what is still missing with /implement <what the app still needs>; the verified increments are committed`, `Or plan anew: /create-app --start-over --auto <request> (CodeLead asks about the template again)` |
| `stopped` | `The automated build did not start: <provider> was not allowed (the answer was no), and <role> uses it` (`--auto`, `--auto-after-plan`) | `Pick a local model for <role> (Settings → Model roles, or modelRoles in .codelead/config.json), then send the command again`, the settings that allow remote models, `Or send the command again and answer y` |
| `stopped` | `The automated build stopped: <what the step does>, and nobody is here to answer` (a step that is hard to undo) | The setting that allows the step, where one exists, then `Or run it where a person answers: the same command at the terminal or in the chat asks this question` |
| `failed` | `Failed to create greenfield plan` (the planner's call failed, and no plan was made) | If the planner gave the same refused plan again, change the layout in your request or choose the default template. For other failures, retry or choose another planner in Settings → Model roles. |
| `failed` | `Automated build stopped: step <id> is blocked.` | `Continue the build: send the request again (Retry)`, `/plan --revise <what to change>`, `/build-step` |
| `failed` | `Automated build stopped at step <id> (<title>): the call that writes the step's files failed.` Other calls say `plans the step`, `writes the step's patch` or `repairs the step`. | `Set CODELEAD_REASONING_EFFORT_DEEP=low, …` (when the call did not go with `low` already), `Or pick another model for the deep role: Settings → Model roles`, `Then send the request again (Retry): the build continues at step <id>, …`. See [When a model call of a step fails](#when-a-model-call-of-a-step-fails). |

## Examples

- Plan a new app and stop, to read the plan first:

  ```console
  /create-app --plan a task manager app with a list of tasks and a done checkbox
  ```

  <!-- described, not captured -->
  ```output
  Create App Plan
  Request: a task manager app with a list of tasks and a done checkbox

  Step 1/4: Analyzing request...
  Step 2/4: No clarifications required.
  Step 3/4: Project specification generated.
  Step 4/4: Execution plan generated.
  Project Specification created.
  Execution Plan created.

  Plan summary:
  1. …

  Next:
  - Review with /plan --show
  - Approve with /plan --approve
  - Revise with /plan --revise <instruction>
  ```

- Build without stopping, and press Enter at the template question. Enter gives no, so CodeLead plans and builds in steps:

  ```console
  /create-app --auto a task manager app with a list of tasks and a done checkbox
  ```

  <!-- described, not captured -->
  ```output
  The CodeLead default template: the app is built in verified increments, on a fixed app shell, with one design direction for every screen.
  It suits an app with several pages. A small game or a single screen often starts better without it.
  Use the CodeLead default template? [y/N]
  > 
  Create App Plan
  Request: a task manager app with a list of tasks and a done checkbox

  Step 1/4: Analyzing request...
  …
  ```

- The same request, answered `y`. The request runs as an increment build:

  <!-- described, not captured -->
  ```output
  Use the CodeLead default template? [y/N]
  > y
  Using the CodeLead default template: the request runs as the increment build (/build-incremental), with the fixed app shell and the design direction.
  Build incremental
  Request: a task manager app with a list of tasks and a done checkbox
  Increment plan (4 increments):
  1. [skeleton] …
  …
  Building the skeleton deterministically (no model call).
  …
  ```

  With `--auto`, CodeLead approves the increments and goes on to the next one by itself. With `--auto-after-plan`, you approve the list of increments first.

- Answer the question ahead, in a script or a saved command:

  ```console
  /create-app --no-default-template --auto a simple snake game
  ```

- Plan in a folder that already holds a project. Enter gives the recommended no:

  ```console
  /create-app --plan a task manager app
  ```

  ```output
  ⚠️  WARNING: Existing project folder detected

  Current folder:
  <your project>

  This folder appears to contain an existing project.

  Reasons:
  - Found a child project marker.

  Why this matters:
  Greenfield build steps may create files that conflict with files already in this folder.
  …
  Continue planning for this folder? [y/N]
  ■ Planning stopped: the folder holds an existing project; next: Open or create a dedicated folder for the app, then send the request again
  ```

- Build without stopping in the same folder. `--auto` takes the recommended no and stops:

  ```console
  /create-app --auto a task manager app
  ```

  ```output
  ⚠️  WARNING: Existing project folder detected
  …
  Continue planning for this folder? [y/N]
  Automated build: answered no, as CodeLead recommends (the folder holds an existing project).
  ■ Planning stopped: the folder holds an existing project; next: Open or create a dedicated folder for the app, then send the request again
  ```

  The result is `stopped`. The last line is the same in the terminal and in the chat.

- The model server does not run. This is a stop, and the problem gives the way on:

  ```output
  Create App Plan
  Request: a task manager app with a list of tasks and a done checkbox

  Step 1/4: Analyzing request...
  Failed to create greenfield plan
  Could not connect to lmstudio at http://localhost:1234/v1.
  If this is LM Studio, make sure it is open and the Local Server is running.
  ```

  In the chat, the problem card says `Send the request again (Retry): the planner is asked again`. Start the model server first.

- Build an app on a data file that is already in the folder. The folder holds `readings.csv`, and Enter gives yes to both questions:

  ```console
  /create-app --auto a reading log app that lists the rows of readings.csv
  ```

  <!-- described, not captured -->
  ```output
  This folder already holds: readings.csv.
  A yes builds the new app in this folder and keeps them: they are moved beside the folder while the app's first files are created, then put back unchanged.
  Where the new app has a file of the same name, yours stays as it is and the app's copy is kept beside it as <name>.scaffold.
  Build the new app here and keep these files? [Y/n]
  > 
  Your files stay in the folder: readings.csv. They are moved beside it while the app's first files are created, and put back unchanged.
  The request names a file of the folder that the app cannot load where it is: readings.csv. A web app serves only the files of its public folder.
  A yes puts a copy at public/readings.csv once the app's files exist. The copy is the app's own file; yours stays where it is, unchanged.
  Copy readings.csv (78 bytes) to public/readings.csv so the app can load it? [Y/n]
  > 
  A copy goes to public/readings.csv once the app's files exist. Your file stays where it is, unchanged.
  …
  The request names a file of the folder: readings.csv (78 bytes). The plan and the steps get a sample of it, never the whole file.
  …
  Your files are back in the folder, unchanged: readings.csv.
  Copied readings.csv to public/readings.csv (78 bytes), the app's own copy: the app loads it from /readings.csv. Your file is unchanged.
  ```

- The same request in a script, where nobody answers:

  ```console
  /create-app --keep-files --copy-data-files --no-default-template --auto a reading log app that lists the rows of readings.csv
  ```

- Start from a template and build without stopping:

  ```console
  /create-app --template vite --auto a task manager app with a list of tasks and a done checkbox
  ```

- A template option without its value is refused:

  ```console
  /create-app --template --auto a task manager
  ```

  ```output
  Missing value for --template: name the template, as in /create-app --template vite --auto <request>.
  ```

## Files

- Writes the plan and the build state to the session folder: `.codeleadsessions/<session>/greenfield/` (`state.json`, `spec.json`, `plan.json`, `build.json` and others). A later session continues from them.
- After a yes to the CodeLead default template, writes `.codelead/default-template.json` with the request. When you send the same request again, CodeLead does not ask again. When the increment build has verified an increment, it does not build over it. It stops with the way out. A no removes the file.
- While the app's first files are created, your kept files wait in a folder beside the app's folder. Its name is the app folder's name with `.codelead-aside` at the end. CodeLead removes it when it is empty. If CodeLead cannot put your files back, they stay there, and the session says where.
- The build steps write the app's files in the folder, each through the patch check.
- When the build finishes in an initialized folder, CodeLead writes the [repository map](../concepts/repository-map.md) of the new app.

## See also

- [`/plan`](plan.md), [`/spec`](spec.md) and [`/build-step`](build-step.md)
- [`/build-incremental`](build-incremental.md)
- [`/greenfield`](greenfield.md)
- [Quickstart: build a new app](../get-started/quickstart-new-app.md)
- [Tutorial: build a new app, step by step](../tutorials/build-a-new-app.md)
- [Start a new app from a template](../tutorials/start-from-a-template.md)
- [Template manifest](../reference/template-manifest.md)
