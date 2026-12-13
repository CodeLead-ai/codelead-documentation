---
title: The System Model
description: What the System Model of an old application holds, how the extraction gate checks it, how you explain a finding, and what the feature map is.
kind: concept
area: modernization
date: 2026-11-20
---

# The System Model

The System Model is CodeLead's map of an old application, read from its source code. It lists every entry point, screen, script and database table, and the links between them, each with its file and line. CodeLead reads it in the Model stage with no model call: the word "model" here means this map, not an AI model.

**In short**
- You know what the System Model holds, and what CodeLead reads to make it.
- You know what the extraction gate checks, and how to explain one of its findings.
- You know what the feature map is, and why the rebuild plans from it.
- You know how a form's two actions become a screen and a command, and what a gap of the map is.
- You know how the journeys draft signs users in, and what to do when a stored model is older than CodeLead's reading.

## Why it exists

A rebuild must do everything that the old application did. Nobody can promise that from memory. The System Model is a complete list, read from the code. The extraction gate checks that the list has no hole that nobody explained. The rebuild's plan is made from it, part by part.

## What it reads

[`codelead model`](../cli/codelead-model.md) reads the application with **recipes**: one for each framework that it knows. A recipe switches on when the project's packages or references name its framework. For the Basic Store sample, the recipes are `aspnet-mvc` and `jquery-browser`. CodeLead also has recipes for Entity Framework 6, ADO.NET, Knockout and RequireJS.

Four passes read the code:

- **server**: the routes, the controllers and their actions, the redirects;
- **surfaces**: the views, their layouts and partials, the display and editor templates, the links and the forms in them;
- **client**: the script code of the pages and what calls it;
- **channel**: the messages that the server pushes to the pages, when there are any.

A view can use a file that no line names. ASP.NET MVC finds a display template by the type of the value. For example, `@Html.DisplayFor(m => order.Status)` on a value of type `OrderStatus` renders `Views/Shared/DisplayTemplates/OrderStatus.cshtml`. CodeLead finds the same file the same way. It reads the type from the view's `@model` line, from the loop around the call, and from the model's classes. Those classes may be in another project of the solution. The model then lists each line that renders the template.

It also reads the database as the code uses it: the tables, the columns and the keys. You can give it the database's own definition: a T-SQL script with `--schema-dump`, or a live copy's catalog with `--schema-from` and `--consent`. CodeLead then confirms or contradicts each table and column. A column of a table that the definition does not hold is neither: it is "not in" the definition.

## How it works

The [Model stage](the-eight-stages.md#5-model) runs `codelead model --source . --project <web project>`, then writes the feature map. On the Basic Store sample, the command prints:

```output
System Model of webapp (basic-store/WebApplication1, inventory: project-file): 289 nodes, 184 edges; 63 entry points, 154 caller records; 5 not resolved, 0 leading nowhere.
Recipes: aspnet-mvc, jquery-browser. Passes: server, surfaces, client, channel ran.
Gate: not passed: 36 findings to resolve (36 unexplained-orphan).
Schema read from the code (schema.md): 4 tables, 28 columns (0 confirmed, 28 inferred), 30 keys, 0 procedures called by name; 4 data accesses not read whole (0 schema-unread warnings).
Written all the same: the model is the evidence the findings are read against (extraction-gate.md names each, with the key to record a reason under).
Written: docs/codelead/rebuild/system-model.json
…
```

- `289 nodes, 184 edges`: the items of the map, and the links between them.
- `63 entry points`: the controller actions that a request can reach.
- `5 not resolved`: places that CodeLead could not read to the end, for example a redirect to an address that the request supplies. Each one is listed in the gate's report.
- `Gate: not passed`: the model is written all the same. It is the evidence that you read the findings against.

## The extraction gate

The extraction gate is the check of the System Model. It reads the model and asks, for example:

- Does every entry point have a live trigger (a link, a form, a redirect), or a recorded reason?
- Does every rendered view have its layout, and every partial a page that includes it?
- Is no **orphan** left unexplained? An orphan is an item that nothing live reaches, and that CodeLead cannot call dead either.
- Did the extraction read the application, and does every pass account for what it read?
- Does the site's root reach an action?

Eight such rules block the gate. Some others only warn, for example a posted field that no parameter reads. The report, `docs/codelead/rebuild/extraction-gate.md`, lists each finding with its place and its key. On the Basic Store sample, the first finding reads:

```output
- entry-point account.confirm-email is neither live nor dead: what could not be resolved at WebApplication1/Controllers/AccountController.cs:450, … could still reach it (`WebApplication1/Controllers/AccountController.cs:178`). Key: `unexplained-orphan:GET /Account/ConfirmEmail`
```

The page `/Account/ConfirmEmail` is part of the ASP.NET Identity template. Nothing in the sample links to it. CodeLead cannot be sure that nothing reaches it, so it asks for a reason.

## Explaining a finding

In the program, you explain a finding on the wizard's page. The Model stage asks one question for each finding that needs a person. For example:

```output
The extraction gate: 3 findings. 2 findings are the ASP.NET Identity scaffold: CodeLead records them itself. 1 needs your word: a question follows.
```

Then the page shows the question, with what the file is and what could reach it:

- **The question**: "Is the display template Views/Shared/DisplayTemplates/Tag.cshtml still used by the application?"
- **What reaches it**: "No line of the application names it."
- **What CodeLead read**: "CodeLead read why it is there (its first comment): "Used by the printed price list: renders a value as a tag.""
- **The buttons**: **Used, as CodeLead read it** (recommended), **Used, for another reason**, **Not used** and **Stop here**.

When CodeLead read a reason itself, one button records it. That reason is the file's first comment, the comment above an action, or the way ASP.NET MVC finds a template. **Used, for another reason** asks you for one short sentence. **Not used** needs no words. The stage writes your answer, who gave it and when into `extraction-dispositions.json`, then it reads the model again. With 4 findings or more, the stage first asks whether to answer each one or to stop and review the report.

When nobody can answer (an unattended run, or a run with no page and no terminal), the stage waits with the title `The extraction gate needs your reasons`. Its way on is **Retry**: run the stage again and answer its questions on the page.

You can also write the reasons yourself. Write a reason under the finding's key in `docs/codelead/rebuild/extraction-dispositions.json`, then read the model again:

```json
{
  "schema": "codelead.extraction-dispositions/1",
  "dispositions": {
    "unexplained-orphan:GET /Account/ConfirmEmail": "ASP.NET Identity scaffold route; nothing live reaches it; answer identity=keep"
  }
}
```

A reason explains a finding. It never changes what the model says.

The program does this for one class of finding by itself. Sometimes every open finding is a page of the ASP.NET Identity template that nothing reaches. Then the Model stage records one reason for each, and reads the model again. On the Basic Store sample:

```output
The extraction gate: 36 findings, every one the ASP.NET Identity scaffold that nothing live reaches (Account/ConfirmEmail, Account/ForgotPassword, Account/ForgotPasswordConfirmation, Account/ResetPassword, Account/ResetPasswordConfirmation, Account/ExternalLoginFailure, Manage/AddPhoneNumber, Manage/EnableTwoFactorAuthentication, Manage/DisableTwoFactorAuthentication, Manage/VerifyPhoneNumber, Manage/RemovePhoneNumber): 36 reasons recorded in docs/codelead/rebuild/extraction-dispositions.json. The model is read again.
…
Gate: passed.
```

Any other finding is yours: the stage asks you about it, as above, and records the scaffold's reasons once you have answered.

> [!TIP]
> **For experienced users:** a finding that is held open only by an unresolved place can also be explained on that place: `unexplained-orphan:<file>:<line>`. One reason then covers every orphan that the place keeps open.

## The feature map

After the gate passes, CodeLead writes the **feature map**: `docs/codelead/rebuild/feature-map.md` and `.json`. It lists every controller action as a feature, in the order of the rebuild's increments. For each feature it gives the old route, the view, the live triggers, and the facts and pins that anchor it. It also says what replaces the feature: an endpoint of the new API, a screen of the new web application, or both.

On the Basic Store sample the map holds `63 features — 20 screens, 0 fragments, 18 commands, 5 content screens, 20 authentication actions`. One row reads:

```output
| 7 | clients.details | `GET /Clients/Details (int? id)` | screen | Clients/Details (0 / 0 / 0) | ClientsController.cs:74, ClientsController.cs:119, Delete.cshtml:12, +8 | 0 (0) | 0 | `GET /api/clients/details` + screen `/clients/details` |
```

The map also names the decisions that come before some features. On the sample: `Authentication: the old app's membership and external logins are not ported action by action; the new API needs an identity scheme …`. That is the `identity` answer of [Set up the rebuild](rebuild.md).

### The kind of a feature

Each feature has a **kind**. The kind decides what replaces it:

- **screen**: a page that shows data. It becomes a screen of the new web application and a `GET` endpoint that gives it its data.
- **command**: an action that changes something. It becomes an endpoint of its own, with the old action's verb (`POST`, `PUT` or `DELETE`).
- **content screen**: a page with no data. It becomes a screen and no endpoint.
- **fragment**: a small piece of a page that other pages fetch. It becomes a `GET` endpoint.
- **authentication**: signing in and managing an account. It waits for the identity decision.

A form is two actions with one name. The `GET` action shows the form. The `POST` action handles what the person sent. On the Basic Store sample, the form for a new client is `ClientsController.Create` twice:

| Feature | Old action | Kind | Replaced by |
|---|---|---|---|
| `clients.create-get` | `GET /Clients/Create` | content screen | screen `/clients/create` |
| `clients.create-post` | `POST /Clients/Create (Client client)` | command | `POST /api/clients/create` |

The empty form needs no data, so its `GET` is a content screen. When a form shows data, its `GET` is a screen, and the `POST` gets the same route with the other verb. For example, the change-password form: `GET /api/manage/change-password` for the screen, `POST /api/manage/change-password` for the command.

CodeLead knows the `POST` action by its shape, not by the words in its code. It has a `GET` twin of the same name, and that twin shows the view of their name: the form. So the `POST` action is **the form's submission**, a command. Its note says what CodeLead saw in its body:

```output
the form's submission of clients.create-get: it redirects on one path and shows the form again on another (post, redirect, get); it calls Clients.Add, which the map reads as a write by its name; …
```

- **it redirects on one path and shows the form again on another**: when the input is refused, the action shows the form again. When it is accepted, it changes something and sends the person to another page. This is the common pattern "post, redirect, get".
- **it calls … which the map reads as a write**: a call whose name says that it writes, such as `Add`, `Update` or `Delete`. A name is a weak sign, so the note gives the calls as CodeLead read them. A call on the page's own state is no sign: `ModelState.AddModelError` adds a message to the form, and changes no data. The same holds for `ViewData`, `ViewBag` and `TempData`.
- **no change was recognised in its body: confirm what it does**: CodeLead saw neither sign. The feature stays a command, and the extraction says it as a gap (see below).

A `POST` action that shows a page and has no `GET` twin stays a screen. For example, a search form that posts its words and shows a list of results: the new screen reads its data from a `GET` endpoint.

### Facts for each action of a form

The facts of a feature come from the [narration](dossier.md#the-narration). The narration has one unit for each declaration of an action. So the `GET` and the `POST` of a form are two units, and each feature gets the facts of its own code. The `POST` unit holds the checks and the change that the `GET` unit does not.

A unit goes to an action of a form only when its lines are exactly that action's lines. They run from its first attribute to its closing brace, in the same file. A narration made today also keeps a digest of each unit's text, so the same lines with other text do not count either. Spaces at the end of a line, line endings and a byte order mark do not change the digest. When the code changed after the narration, the units of the form match neither action, and neither action gets a fact from them.

An older narration has no digest, and its unit may start at the action's first line of code, below an attribute. Such a unit still goes to the action when it ends at the action's closing brace. There is one risk with an older narration. The two actions of a form may change places in the file after the narration. The unit's lines may then fit the other action: the same lines, or the same lines below that action's attribute. In that case an older narration gives the unit to the other action. Narrating again removes this risk.

An action with no twin of its name gets the units of its name, whatever their line numbers say. So an edit to the code after the narration, such as an attribute added above an action, takes no fact away. There is one exception: a unit whose lines are exactly another method with the same name, such as a helper. That unit describes the helper's code, so the action does not take it, and the extraction says so as a gap. Line numbers only tell the two actions of a form apart.

A narration made before this rule has one unit for the name: the first declaration's, usually the `GET`. Read today, it still gives that unit to the `GET` feature, and the `POST` feature has no fact. The extraction says so as a gap. To give the `POST` its facts, narrate again (see [Narrate the code before you pin it](../how-to/narrate-before-pins.md#narrate-again-after-a-change)), then extract again.

### Gaps

Some things the map cannot say of a feature. Then the plan would build the feature from nothing, so CodeLead says it to you. A gap is always about what CodeLead read:

- **Not read**: CodeLead did not read the action's own code. For example, the survey lists a `POST` action that the source files no longer hold. The feature gets no fact and no sign of a change. CodeLead never gives it the facts of its `GET` twin. When no file of a controller was read at all, this is one line for the controller.
- **Narration failed**: the model call for the action's unit failed. The gap gives the reason.
- **Narration out of date**: the units of a form's actions match no declaration of their name in the files that CodeLead reads now. Neither action gets a fact from them. The gap says why for each unit:
  - the file changed after the narration, for example a method was added above the form, or its two actions changed places;
  - or an older narration read the block in another way;
  - or the unit was narrated from another copy of the controller, and the gap names that copy.

  Narrate again.
- **No facts**: the narration has no fact for a screen or a command. The gap says why:
  - the unit stated nothing;
  - or the narration has a unit only for another declaration of the name, such as the action's twin or a helper method;
  - or the narration has no unit at all.
- **No change**: a form's submission in whose body CodeLead recognised no change.
- **Not narrated**: the narration gives no fact for a whole controller, for example when every model call failed. This is one line for the whole map, not one gap for each feature.

**Not read** is said with or without a narration. **Narration failed**, **Narration out of date**, **No facts** and **Not narrated** are said only when the map read a narration of the project. **No change** is said only about a body that CodeLead read. Sometimes the narration would leave an action out again, for example for a reason in the source files. Then the gap says that reason, and does not ask you to narrate again.

A gap never fails the extraction, never holds the gate, and never stops a run. CodeLead says it in three places:

- in the extraction gate's report, `extraction-gate.md`, under `The feature map's gaps (shown, never blocking)`;
- in the words of `codelead model`, after the files that it wrote;
- in the Model stage's summary.

Each gap names the feature, the old action and its file and line, why it matters, and what you can do. The Basic Store sample with its narration made before every action had its own unit has 8 gaps: the `POST` of 8 forms. The stage's summary ends `the feature map written, with 8 gaps for a person, never blocking (the extraction gate's report lists each: clients.create-post, manage.add-phone-number-post and manage.change-password-post, …)`. One gap reads:

```output
- manage.change-password-post has no facts: the narration has a unit for another declaration of ManageController.ChangePassword and none for this one (ManageController.ChangePassword (POST), at WebApplication1/Controllers/ManageController.cs:227), as a narration made before every declaration had a unit of its own. The plan would build it from nothing. Narrate again, then extract again; or confirm what it does before its part is built.
```

What to do: narrate again, then extract again. Or read the old action's body, and say what it does in its part before the part is built.

## The journeys draft

`codelead model` also drafts journeys from the code: `docs/codelead/rebuild/journeys.draft.json`. A journey is a path that a person takes through the application, step by step. Each step asserts the first outcome that the model knows of it. [`codelead rebuild init`](../cli/codelead-rebuild-init.md) merges the draft with the Analyst's recordings and the Explorer's stories. See [Journeys format](../reference/journeys-format.md).

How a drafted journey signs its user in depends on how the old application signs users in:

- **Windows sign-in, a token, or a directory's accounts**: the users are accounts that the walk is given. Nobody is registered.
- **A sign-in form of the application's own, with its own accounts**: the users are accounts that the walk is given too. The model reads the form's sign-in action, its account field and its hidden fields. Often the old application sent a visitor who opened `/` to its sign-in page. Then a journey of a signed-in user starts as that visitor: it opens `/`, and expects the sign-in page. The next step signs in with the walk's account, and expects the page where the old sign-in sent it. Then come the feature's own steps. When the root is open to a visitor, the journey signs in once its steps reach the sign-in form. When the model knows no way there, the step's title says that a person adds it.
- **Any other site**: the walk registers new users through the screens, in every run.

The draft never holds a password. A sign-in step types `{user.account}` and `{user.password}`. The walk reads the password when it runs, from `CODELEAD_WALK_PASSWORD_<USER>` or from its credentials file. Each account is a placeholder, such as `walk-user-1@example.com`. For a walk of the old application, replace it with a test account. See [What a given identity does](../reference/journeys-format.md#what-a-given-identity-does-and-what-it-does-not).

> [!NOTE]
> **New to this?** Many old applications send a visitor who is not signed in to their sign-in page. There, a journey that opened `/` as a visitor and expected to stay at `/` would fail, on the old application and on the rebuild. So the draft signs in first, as a person does.

## When CodeLead reads more than the stored model

The System Model records which reading of the code extracted it: `extractedBy` in `system-model.json`. It holds the reading's number and the CodeLead build that ran `codelead model`, for example `"extractedBy": { "reading": 1, "build": "codelead 0.1.0 (<COMMIT>)" }`. CodeLead raises the reading's number when a reader of the code changes what a model holds. The feature map records the same stamp under `source.systemModel`.

A model with an older reading, or with no `extractedBy`, lacks what the newer readers read. CodeLead never extracts the model again by itself, because an extraction writes files in the old application's folder. It says so, with the commands to run:

- **The rebuild's plan** warns with `model-reading-old`. The start of `codelead rebuild run`, its dry run and `codelead rebuild init` print the warning as a note.
- **`codelead modernize status`** prints an `Older reading:` line under the Model stage.

The plan's note reads, for a model stored before CodeLead numbered its readings:

<!-- described, not captured -->
```output
the System Model of webapp (extracted <TIME>) was extracted by an older reading (none recorded: it was extracted before CodeLead numbered its readings) than this build's (1): what the readers since then read is not in it: run `codelead model --source . --project webapp` in the old application's folder (../basic-store), then `codelead rebuild journeys --refresh` here to bring its journeys draft into the rebuild's copy; the plan reads the new model and feature map at its next turn: a part whose endpoint's proposal they move is planned again (proposal-moved), and a part accepted already stays accepted when only its request's words would change (reopen it to compose it anew)
```

What to do:

1. In the old application's folder, run `codelead model --source . --project <WEB_PROJECT>`, or the program's stage: `codelead modernize run model`.
2. In the rebuild's folder, run [`codelead rebuild journeys --refresh`](../cli/codelead-rebuild-journeys.md). The rebuild's copy of the journeys then takes the new draft.
3. Review the copy with `git diff`, and commit it.

An accepted part stays accepted. To compose it again from the new model, reopen it with `/modernize --transform T9 --reopen <PART_ID> --reason "<WHY>"`. The plan then plans it again, and its next composition revises its work in place. See [Reopen a part](rebuild.md#reopen-a-part).

## Details

- **The files** are all in `docs/codelead/rebuild/` of the old repository. `system-model.json` is the model, and `model.md` shows its identity and rules for people. The others are `extraction-gate.md`, the drafts `journeys.draft.json` and `truth.draft.json`, `schema.json`, `schema.md`, `feature-map.json` and `feature-map.md`.
- **The journeys draft** cannot carry the reading's stamp, because the journeys format refuses other keys. The model written beside it carries the stamp for both.
- **Exit codes** of `codelead model`: `0` the gate passed, `1` it did not, `2` nothing could be read or written.
- **Several projects**: `--project <NAME>` names the web project. `--project-root <FOLDER>` says which of several projects that build one assembly is read.
- **Nothing half-written**: CodeLead makes every file in memory first. An extraction that read nothing writes nothing, and the model stored before stays.

## What it is not

- **The System Model is not an AI model**. Its reading is deterministic. The same code gives the same model.
- **The System Model does not read Web Forms pages**. A Web Forms project has no server recipe, so its model holds only the database (schema only). Its pages are not mapped, and they are not rebuilt.
- **The System Model does not read the controllers of an MVC area** (a folder such as `Areas/Admin`). The area's pages stay findings that a person explains. A partial or a template that an area's page names is found in the area's own folders first, as ASP.NET MVC finds it. For example, `@Html.Partial("_Menu")` in `Areas/Admin/Views/Roles/Index.cshtml` finds `Areas/Admin/Views/Shared/_Menu.cshtml`.
- **The System Model is not a test**. It says what the code can do. The pins and [the walk](walk-and-parity.md) say what it does.

## Related content

- [`codelead model`](../cli/codelead-model.md)
- [`codelead rebuild journeys`](../cli/codelead-rebuild-journeys.md): bring a new draft into the rebuild's journeys
- [The eight stages](the-eight-stages.md#5-model)
- [The rebuild](rebuild.md): the plan is made from the model and its feature map
- [`codelead register`](../cli/codelead-register.md) and [`codelead seed`](../cli/codelead-seed.md): read the model's files
- [The behaviour register and seed data](../concepts/register-and-seed.md)
- [`/modernize --rebuild-map`](../chat-commands/modernize.md#--rebuild-map)
- [Glossary](../concepts/glossary.md)
