---
title: The rebuild
description: How CodeLead builds a new application beside the old one, part by part, from a template, a plan and the journeys, and runs it unattended under caps.
kind: concept
area: modernization
date: 2026-12-19
---

# The rebuild

A rebuild is a new application, made in its own folder beside the old one, that does what the old one did. CodeLead makes the folder from a template, plans the work in small parts, and builds the parts one after another. Each part is checked against the old behaviour before the next one starts. Two stages do this work: Set up the rebuild, then Rebuild.

**In short**
- You know when to rebuild and when to upgrade in place.
- You know what `codelead rebuild init` makes: the template, the manifest, the run profile, the journeys and the plan.
- You know how the plan cuts the work into parts and lanes, and how a step's two ends order the parts.
- You know what the unattended run does, where it stops, and what a parked part is. You know why a later part cannot undo an accepted one.

## When two features propose the same route

The plan warns with `route-conflict` when two endpoint parts propose the same method and path, or two screen owners propose the same route. Method case, path case, trailing slashes and names inside `{…}` parameters do not make another endpoint; another HTTP method does. A command wiring a control onto an existing screen is not another screen owner.

The first part in plan order can build as usual. Later unbuilt duplicates wait on you and receive no composition, repair or stronger-model call. Already accepted or landed work is preserved; if that owner occurs later in the plan, an unbuilt duplicate waits for it instead. The plan, run summary and Build and verify card name both parts and give the same remedy. Extract the model again, or drop one of the duplicate features, then make the plan again. The hold clears when the proposals no longer collide. Reopening a part alone does not clear a duplicate proposal.

## When to rebuild, and when to upgrade in place

| Upgrade in place, with [transforms](transforms.md) | Rebuild |
|---|---|
| The old code can stay, and parts of it can move to current .NET. | The old stack has no way forward, for example ASP.NET MVC 5 on System.Web. |
| A class library, a project format, a dependency, a security finding. | The web layer: the pages and the actions behind them. |
| Each change is small, and the pins prove it. | Each part is new code, and the journeys prove it. |

The two work together. On the Basic Store sample, Upgrade in place moves the data layer into a library and gives it a current target. The rebuild then makes a new API and a new web application in place of the MVC pages.

The rebuild reads the [System Model](system-model.md) and its feature map, so it needs an application that the model reads: today, ASP.NET MVC. A Web Forms project has no rebuild of its pages.

## Set up the rebuild

[`codelead rebuild init`](../cli/codelead-rebuild-init.md) makes the rebuild. The program's Set up the rebuild stage runs it with your answers. It needs two answers when the old application signs users in and reaches a database. Without them, it refuses and makes nothing:

```output
Refused: Answers the manifest needs are missing: identity: the old application signs users in (20 account features). Pass --identity keep (the new API keeps the accounts, with ASP.NET Core Identity over the old user tables) or --identity drop (the rebuild has no sign-in; the account features are dropped); database: the old application's code reaches a database (4 tables). Pass --database <connection name> (the name of the connection string the new API reads, kept out of the repository) or --database sample-seed (the new API starts on a sample database, put back before every journey).
  The way out: Run the command again with the answers, for example: codelead rebuild init --out <folder> --identity keep --database sample-seed
Nothing was made.
```

With the answers, on the Basic Store sample:

```console
codelead rebuild init --out ../basic-store-rebuild --identity keep --database sample-seed --no-install
```

```output
Rebuild of webapp (.) from the template dotnet-next-shadcn (…/dotnet-next-shadcn), in ../basic-store-rebuild.
Template: 43 files copied.
Ports: the API on 5081 (the template's 5080 moved), the web on 3000; the old application answers on 5080 (the program's address), 44366 (webapp.csproj's IISUrl), 52895 (webapp.csproj's DevelopmentServerPort), and both run side by side for the walk.
Git: the folder is a git repository; what is made is committed at the end.
Install: skipped (--no-install): run npm install in ../basic-store-rebuild before the first run.
Manifest: docs/codelead/rebuild/rebuild.json: aspnet-mvc-to-api-and-spa; API api/Api/Api.csproj (net10.0), web web; identity keep, database sample-seed, channel none.
Run profile: API npm run api:dev on http://localhost:5081, web npm run dev on http://localhost:3000; clock America/Los_Angeles; parking after 3 attempts; day reset node scripts/reset-sample-seed.mjs; unattended caps 12 parts, $20, 480 minutes.
Journeys: docs/codelead/rebuild/journeys.json: 20 journeys (model 20, analyst 0, explorer 0); 0 duplicates removed.
CodeLead: initialized (config, repository map, a board); no licence in the old application to copy; .codelead/CONVENTIONS.md to fill in; the gate .codelead/validation.json: API build (npm run api:build), API tests (npm run api:test), web build (npm run build), web tests (npm run test).
Plan: 80 parts: 68 planned, 12 dropped (10 parts dropped: nothing live reaches them); blockers: none. Written: docs/codelead/rebuild/rebuild-plan.json and docs/codelead/rebuild/rebuild-plan.md.
Dry run: refused:
  - The model of the default role, the preflight role, the architect role, the repair role does not answer: lmstudio (http://127.0.0.1:9/v1) answered no list of its models (…).
Evidence: .codelead/evidence/ev-20261120082318-c5dj0f.json (rebuild-init · failure).
Commit: efee766 "CodeLead: the rebuild's scaffold from dotnet-next-shadcn", with this machine's git user: the rebuild starts on a clean tree.
Not ready to run: answer the dry run's problems above; codelead rebuild run --dry-run in the folder checks again.
```

Read the new lines:

- `Ports:` the new API and the old application run side by side during the walk. The old application answers on 5080, so CodeLead moved the API from the template's 5080 to 5081. It reads the old ports from the program's address, the run profile, the project file and the launch settings.
- `Commit:` CodeLead committed what it made, with this machine's git user. The Rebuild stage then starts on a clean tree. `--no-commit` leaves the commit to you. When git has no user, the line says `Commit: not made: no git user is configured …`.
- `Run profile:` how CodeLead starts the new API and web application. An origin is the scheme, the host and the port of an address, so `http://localhost:5081` and `http://localhost:3000` are two origins. When the System Model reads a sign-in action in the old code, the rebuild signs users in with a cookie. With `--identity keep` and two origins, `init` writes one more check into the run profile. The check asks whether the API lets the web application's origin call it with the session's cookie. In that case, the line names the check before the caps, for example:

  <!-- described, not captured -->
  ```output
  Run profile: API npm run api:dev on http://localhost:5081, web npm run dev on http://localhost:3000; clock America/Los_Angeles; parking after 3 attempts; day reset node scripts/reset-sample-seed.mjs; the check "the SPA's origin may call the API with the session's cookie" (OPTIONS http://localhost:5081/api/me, before every walk); unattended caps 12 parts, $20, 480 minutes.
  ```

  See [Run profile](../reference/run-profile.md#checks).

This run had no model server, so the dry run is refused. With a model server that answers, the dry run passes. The last line then says `Ready: run codelead rebuild run in ../basic-store-rebuild.` With `--no-commit`, or when the commit was not made, it says `Ready: commit the folder, then run codelead rebuild run in …`.

### The template

The default template is `dotnet-next-shadcn`: an ASP.NET Core API with its tests, and a React web application, with their build and test scripts. CodeLead looks for the template by name in `greenfield.templates` of the configuration, then in the folder that `CODELEAD_TEMPLATES_DIR` names, then in `../codelead-templates/`. `--template` also takes a folder or a git address. See [Template manifest](../reference/template-manifest.md).

### The manifest

`docs/codelead/rebuild/rebuild.json` is the rebuild's manifest. It names the old application, its feature map and its web project. It names the targets, and it keeps the decisions. On the Basic Store sample:

```json
"source": {
  "repository": "../basic-store",
  "featureMap": "../basic-store/docs/codelead/rebuild/feature-map.json",
  "webProject": "webapp",
  "libraries": []
},
"targets": {
  "api": { "project": "api/Api/Api.csproj", "tests": "api/Api.Tests/Api.Tests.csproj", "stack": "aspnetcore", "framework": "net10.0", "routePrefix": "/api" },
  "web": { "path": "web", "stack": "react, next, tailwind, shadcn-ui, typescript" }
},
"decisions": {
  "identity": "keep: the new API keeps the old application's accounts and signs users in with ASP.NET Core Identity over the old user tables (codelead rebuild init --identity keep)",
  "database": "sample-seed: the new API starts on a sample database seeded at start-up (api/Api/sample-seed.db); the day reset (run.reset) puts the seed back in it before every journey, in place while the API runs, so that each journey starts on the seed",
  "channel": "none"
}
```

See [Rebuild manifest](../reference/rebuild-manifest.md).

> [!IMPORTANT]
> With `identity` keep, the sign-in part registers a stand-in directory for Development and the tests only. The part `user-directory` builds the real directory, which checks a password against the old user table. Until it is accepted, a build for production signs nobody in. When CodeLead cannot read the old password check, there is no such part, and a person adds the real directory. See [The user directory](#the-user-directory).

### The run profile

The manifest's `run` block is the **run profile**. It says how CodeLead starts the new API and the new web application, where each one answers, and which page says that it is ready. It also holds the clock's time zone, the day reset that puts the database back before each journey, and the caps of an unattended run. See [Run profile](../reference/run-profile.md).

### The journeys, from three sources

A **journey** is a path that a person takes through the application, step by step, with what each step must show. CodeLead merges the rebuild's journeys, `docs/codelead/rebuild/journeys.json`, from three sources:

1. **The Analyst's recordings**, from the Observe stage. A recording counts when its `journeys.json` passes the walk's check as a whole. A recording with no `journeys.json` is not read: [`codelead modernize continue`](../cli/codelead-modernize-continue.md#a-recording-that-is-not-drafted) names it and asks you.
2. **The System Model's draft**, `journeys.draft.json`.
3. **The Explorer's stories**, from the Read stage: one journey for each screen that it reached.

When two journeys are the same, CodeLead keeps one. It judges this by where the journey ends and what its last step expects. The Analyst's journey wins over the model's, and the model's over the Explorer's. See [Journeys format](../reference/journeys-format.md).

`rebuild init` makes this copy once. The copy is the rebuild's own: you commit it, and you can edit it. When `codelead model` runs again in the old application, its draft can change. For example, a newer CodeLead drafts a sign-in for a site that signs in its own accounts. The copy does not change by itself.

The plan warns with `journeys-draft-moved` when the copy stands otherwise than the draft. Its note names the journeys that the draft writes otherwise, and the command to run. [`codelead rebuild journeys --refresh`](../cli/codelead-rebuild-journeys.md) replaces the copy's drafted journeys with the draft's. It keeps the Analyst's and the Explorer's journeys and the journeys written by hand. It also keeps a drafted journey that a person marked with a `note` or a `covers` list. Review the change with `git diff`, and commit it. An accepted part whose own steps the refresh changes is judged again, as [below](#when-a-parts-steps-change).

## The plan and its parts

The plan cuts the rebuild into **parts**. CodeLead computes it from the System Model, the feature map, the manifest and the journeys, with no model call. A part is one of these:

- a **prerequisite**, such as `identity-seam`, the place where the new code reads who the user is;
- the **data access**, `data-access`, the way the new API reaches the old database
- the [kept account store](#how-the-api-uses-the-kept-account-store), `identity-store`, when the API keeps a mapped sign-in provider
- a part of the **shell**: its start-up, its menu, its real-time channel;
- an **endpoint** of the new API, such as `clients.index:endpoint`;
- a **screen** of the new web application, such as `clients.index:screen`.

Each part has its needs: the parts that must land before it. Each part has a state:

| State | What it means |
|---|---|
| `planned` | To compose. A part whose accepted work is no longer in the code is `planned` again. So is a part that a person [reopened](#reopen-a-part). |
| `accepted` | It landed, and its walk accepted it on its own steps as they are now. When its own steps changed since that walk, it is [accepted before, to be judged again](#when-a-parts-steps-change). |
| `landed`, `landed-not-accepted` | It landed, and its walk did not accept it. `landed` still has repair rounds. |
| `satisfied` | It is in the code already, and its own steps pass in the walk. It is not composed again. |
| `not-walked` | It landed, and no walk could judge it. It is not finished. What needs it goes on, with a warning. When its own steps wait on a failing step of another part, the plan names that part. See [A step has two ends](#a-step-has-two-ends). |
| `parked` | Its attempts did not land. It waits for a person. |
| `dropped` | The old application does not need it. |

A part can also wait for something its walk needs:

- **A missing sample record.** Suppose the walk tries to click “Client 723” on a list. The link shows the client's stored name, but the sample rows contain no client with that name. Add the row to the sample seed or run `codelead rebuild recorded-seed` to use rows from the recording, then walk again. An application can compute an order number from its ID. The order can exist even when that number is missing from the seed text.
- **A missing sign-in.** Suppose the walk tries to open “My account,” a link that only a signed-in user can see. If no part of the plan supplies a sign-in, the account screen waits. Once the rebuild provides a working sign-in, walk the protected page again.
- **The walk's own account.** When you keep the old sign-in, the walk registers a disposable account and signs it in before a protected page. Suppose the rebuilt register form answers 500. Then the walk blocks those steps, and their screens wait. The walk names the form and the answer it got, for example `POST /api/account/register answered 500`. Look for the fault in `register:endpoint` and `register:screen`, or in the sign-in pair when the sign-in failed. Walk again once the account can register and sign in.
- **A refusal with no words.** Suppose a step sends the "Create order" form as the old page leaves it. The API answers 400 with an empty body. The walk accepts such a refusal only when the page shows its words. No page can show words that the API did not send, so the screen waits. The walk names the refusal, for example `POST /api/orders/create 400: it says no words a page could show`. Words that the walk cut or hid count the same. Look for the fault in the endpoint that answers the form: its refusal must say why. Walk again once it does.

None of these waits uses a repair round, sends the part to a stronger model, or parks it. The part still needs to pass its own checks before it can be accepted.

A **blocker** is a reason that stops the whole plan, such as a finding of the extraction gate that nobody explained. Nothing is composed while a blocker is open.

The plan drops what the old application does not need:

- a part of the shell with nothing to rebuild, such as a real-time channel that the old application never opens;
- a feature that the System Model calls dead, or that a decision drops;
- a feature that nothing live reaches. Its reason in the extraction gate says so, for example the ASP.NET Identity template's pages that no menu or link opens. The plan drops these whatever the `identity` answer is, and counts them in its summary.

[`codelead rebuild --plan`](../cli/codelead-rebuild.md) prints the plan. On the Basic Store sample:

```output
Rebuild plan of webapp: 80 parts (10 parts dropped: nothing live reaches them), 0 blockers. Nothing is written: /modernize --rebuild-plan writes the plan's files.
Parts, in order:
  1. identity-seam (prerequisite; lane foundations): planned
  2. shell:startup (the shell's start-up; lane foundations): dropped
  3. shell:menu (the shell's menu; lane foundations): planned
  4. shell:channel (the shell's channel; lane foundations): dropped
  5. clients.create-get:screen (screen; lane clients): planned
  6. clients.index:endpoint (endpoint; lane clients): planned
…
Lanes: foundations (4 parts) then 5 lanes: clients (14 parts, chain 4), orders (15 parts, chain 4), products (14 parts, chain 4), home (6 parts, chain 2), manage (27 parts, chain 5); critical path: identity-seam, shell:menu, manage.index:screen, manage.manage-logins:screen, manage.link-login:endpoint, manage.link-login:screen.
```

On this sample, 12 of the 80 parts are dropped. Two are parts of the shell with nothing to rebuild: the old layout's start-up calls no entry point, and the layout opens no real-time channel. The other 10 belong to seven Manage pages of the ASP.NET Identity template, such as `manage.add-phone-number-get`, that nothing live reaches.

### How a screen is made

A screen part asks for a page of the new web application. CodeLead reads the web application's layout from its packages and folders, and asks for the screen in that layout:

- **A Next.js app router**, as in the default template: the screen is the page file of its route's folder. The screen at `/clients/create` is `web/src/app/clients/create/page.tsx`, with its test beside it, such as `page.test.tsx`. No router file changes, because the folder is the route. A route parameter such as `{id}` becomes a folder `[id]`.
- **A React Router application**: the screen is a component in the existing pages folder. Its route is registered where the other pages are registered.

The rest of the rebuild reads the same layout. For example, [parity](walk-and-parity.md#parity-of-a-rebuild) reads an app router's routes from its folders. It reads a React Router application's routes from its route table.

### The site's root

The old application's root, `/`, often shows the page of one action, such as Home/Index, without a change of the address. The screen part of that feature then builds `/` too, so the rebuilt root shows the same screen. `rebuild-plan.md` says so on the part: `- The site's root: this screen is served at / as well (the old root, <PLACE>, reached home.index)`. When the old root sent a visitor to its sign-in page, the part's request asks the rebuilt root to do the same.

Sometimes the model cannot tell which page the root shows, for example when the old root reaches two such pages. Then the plan warns with `site-root`, and no part builds `/`. The root stays as the template left it. The same warning says why when the root's feature has no screen part in the plan.

### A step has two ends

A step of a journey often clicks a control on one page and reaches another page. For example, a step clicks the link "New client" on the home page, and reaches the screen at `/clients/create`. The plan reads both ends. The step judges the screen that it reaches, once the page that holds its control exists. So the plan builds the page with the control first: the screen at `/clients/create` needs the home screen. The home screen's request asks for the link "New client" to `/clients/create`, even before that screen exists.

Sometimes a screen lands, and the page with its control is not accepted yet. Its own step cannot pass, and nothing else fails. Then the part is **accepted on what regresses**: the walk found no regression and no new finding, and only that step waits. Its accepted contribution meets the needs other parts have on it. Its remaining journey checks hold only itself. Changed own steps and work that landed without acceptance still hold dependents. Once the page's part is accepted, the run judges the waiting part again by itself, with no model call.

This holds within one run too. The run may have judged the part already, while the page was missing. A judgement made after the page is accepted is a new judgement, so the run makes it. It makes one for each acceptance the part waited on, never more. Until then, the model ladder does not take the part, and no person is asked about it.

Some controls are written once per row, such as an "Edit" link in each row of a list. The old view gives each link its row's values, for example `new { id = product.Id }`. Then the request says the address with its value, and which field of the row gives it:

<!-- described, not captured -->
```output
the link "Edit" to /products/edit?id=…, once per row (the old view wrote it once per row with id = product.Id: each row's link carries id the row's Id (id in the rows the page reads), as the screen there reads it from its address)
```

A screen that landed before its request said so is read again, with no model call. When its page writes the address with no value, the plan plans it again, to be revised in place. Its next request opens with `(revised in place for its rows' links: …)`. When that revision landed and the page still writes none, it is a person's turn.

Some links take their name from the data, such as an order's number in each row of a list. A step of a journey clicks one by the name it saw, such as "ORD-00004". The request names such a link by what the old view wrote, and gives the clicked names as examples:

<!-- described, not captured -->
```output
the link whose name is a value of the data (the old view wrote its name from `order.OrderNumber`; the journeys click "ORD-00004", a value of it) to /orders/details?id=…, once per row (the old view wrote it once per row with id = order.Id: …)
```

The request asks for the link in every row, named by that row's own value. This holds only where the old view writes such a link on that page. A page that landed before its request said so is not planned again by itself. The parts that wait on it name it, and a person reopens it.

A step of a journey also waits on the steps before it. When an earlier step fails, the walk cannot reach the later ones. Then a part whose own steps come later lands, and no walk judges it. For example, the screen at `/clients/index` lands, and its step waits on the sign-in step, which fails. The plan names the part whose step it waits on, and that part's state:

<!-- described, not captured -->
```output
landed (ev-<ID>), and its acceptance was not judged (own-steps-unreachable): its own step clients.edit-post-3 waits on clients.edit-post-2, which fails, a step of sign-in:screen (accepted before, its steps changed since: to be judged again); the run judges it again by itself once that step passes
```

Such a part is not finished, and the run counts it as work left. Once the stored walk of the tree reaches its steps, the run judges it again by itself, with no model call. When the plan cannot tell which part owns the step, it says so. A page and a step follow one rule: a part that another part keeps from being judged waits on that part.

When the plan cannot tell which page a step acts on, it warns with `step-page-unknown`. Any of these settles it:

- an `open` before the click;
- a step before it that expects where it ends;
- a title that names the control's place;
- a `covers` list in the journey.

See [Journeys format](../reference/journeys-format.md#steps).

A step with no action of its own can never pass, when it expects to reach another page. The draft writes such a step only when it can name nothing that the walk can find. See [Steps a person completes](../reference/journeys-format.md#steps-a-person-completes). No part is judged on such a step:

- The plan leaves it out of every part's own steps, and warns with `person-step`.
- The part's `Steps` line says `for a person to complete (no action of its own, not judged): <STEP>`.
- A part that waits behind such a step says so, and names the way out.
- A landed part whose walk failed only on such a step is judged again by the run itself, with no model call.

#### The path of a step

A link's text is often data. For example, the home page lists the latest orders. Each order number is a link to that order's details, written as `@Html.ActionLink(order.OrderNumber, "Details", "Orders", …)`. No old view writes "ORD-00004", so the old code cannot say where that link is. So the plan reads the step itself first:

- A step starts on the address it opens. Without one, it starts where the step before it ended.
- Each click happens on the page that the action before it reached.
- The last click reaches the address that the step expects. A click in the middle can be learned from other steps. Such a step is by the same user, and does the same clicks from the same address. The click reaches the page where that step ends. Every such step must agree. When they disagree, the landing stays unknown.
- A label of the old menu belongs to the menu. The menu is on every page.

A step opens `/`, clicks "ORD-00004", and expects `/Orders/Details/4`. It passes through the home page. So the details screen needs the home screen, and the plan builds the home screen first.

The plan reads the old views only when the path says nothing. When the two disagree, the plan follows the path and warns with `step-page-path`. When neither can place a click, it warns with `step-page-unknown`.

#### When the walk stops on another part's page

A failure is the part's own, unless two sides agree that it lies elsewhere:

- the step's own path puts the click on a page that another part builds, and
- the walk stood on that very page when the click found nothing.

When both agree, no change to this part can fix the step. The acceptance line says that the step was not reached:

<!-- described, not captured -->
```output
explore.visitor.orders-details-4.1 (not reached: nothing to click named "ORD-00004" on the home page, which another part builds and is not built yet: the home screen (/home/index, planned))
```

Any doubt keeps the failure the part's own, and it gets its repair rounds as before. Some examples:

- The click is on the part's own page.
- The walk stood somewhere else, for example because the part's page sent the visitor to `/`.
- Several controls share the label, such as "Save changes" on two forms.
- The label belongs to the old menu.
- The link is written in a shared fragment, such as a partial view of recent orders. Another part may build that fragment.
- The step passes in one walk after the change and fails in the other. It is flaky, and stays the part's own.
- The two walks after the change stopped at different actions of the step. They disagree, so it stays the part's own.

A failure that this change caused is always the part's own. The walk before the change tells, compared action by action with the walk after it. A step can click the same name twice, such as "More" and "More" again. Each `clicked "More"` in the walk's words counts one of them.

The walk before got past the click when it went further than the walk after. On its own page or another accepted page, the missing control counts against this change and the part gets its repair rounds. On another unfinished page, a past pass cannot establish ownership; the path and observed stop decide as below. These show how far the earlier walk went:

- It passed the step.
- Its words say it clicked that control, such as `(clicked "ORD-00004"; clicked "Edit order")`.
- It failed at a later action of the step: a click, a field to fill, a choice, a drag.
- It failed on a page that the step reaches only after that click.
- It failed only on what the step expects.

What else decides depends on the page's part:

- **The page's part stands.** It is accepted, present in the code, or landed with no walk that judged it. A control missing there now is suspect. The failure lies elsewhere only when the walk before stopped at that same action on that same page. In every other case it is the part's own, with a repair round. This holds when the walk before passed or went further, and when its words do not say where it failed. It holds when the walk before did not run the step, and when there was no walk before.
- **The page's part is not built yet, or not accepted.** Then the path and the observed stop decide. Even a previous pass or a later action is not proof that this part owned a control on another unfinished page. The judgement and plan use the same rule. Without proof of both the path and the page where the walk stopped, ownership stays with this part. Two cases differ:
  - **There was no walk before.** The failure is still named as that part's, but a repair round is offered. Nothing shows what the change did.
  - **That part's page is in the code, but not accepted yet.** The wait lasts until that part is accepted. Then the run judges this part again, and a failure that remains is its own.

When the step was not reached, no repair round is offered. The part is accepted on what regresses, and it waits. The plan says:

<!-- described, not captured -->
```output
accepted on what regresses (ev-<ID>): it waits on the home screen (/home/index, planned), which its steps pass through (its own steps explore.visitor.orders-details-4.1, …), with no repair round; walked once the home screen (/home/index) is accepted, when the run judges it again by itself
```

For a page that the step's path places, the plan waits only when the walk's judgement said so. A page that only the old views place still makes the part wait, as before this rule. Once the home screen is accepted, the run judges the waiting part again by itself, with no model call. When the plan drops the home screen later, the wait ends. The step is then no part's own, and the run judges the part again on the steps it has left.

The page's part can stand and still lack what the step clicks. It may be accepted, present in the code, or landed with no walk that judged it. Then reopening the waiting part does not help. The part waits on you, not on the run:

- The run takes neither part.
- The plan's standing counts the part among those waiting on a person, never as ready.
- The run's summary holds a `reopen-page` ask. The card offers **Reopen** for the page's part. The reason is filled in with what the steps click there, and you can change it.
- The plan warns with `page-lacks` about the page's part, and names the command that reopens that part.
- The run and the dry run say why they leave the part:

<!-- described, not captured -->
```output
Not taken: orders.details:screen waits on a person: home.index:screen is accepted, and its page lacks what the own steps of orders.details:screen pass through: nothing to click named "ORD-00004" on the home page; reopening home.index:screen, not orders.details:screen, plans home.index:screen again with this reason, and the run composes its page again; orders.details:screen is judged again by itself once home.index:screen is accepted again: /modernize --transform T9 --reopen home.index:screen --reason "its page lacks what the own steps of orders.details:screen pass through: nothing to click named "ORD-00004" on the home page"
```

A reopen does not promise that the steps then pass. It plans the page's part again with the reason, and the run composes it again. Once you reopen the page's part, or it changes in any other way, the waiting part waits on it plainly. It is no longer your turn. When that part is accepted again, the run judges the waiting part again by itself.

#### A page that no part builds

A screen may need sign-in even when no part of the plan builds it. **Build and verify** counts the screen and the parts behind it together under the missing sign-in. Reopening the screen cannot supply sign-in, so the card leaves out that button. You can still build unrelated parts that are ready.

Some pages have no part in the plan. For example, a decision replaces the old sign-in pages, so no part builds `/Account/Login`. A step can expect text that only such a page shows. No model can make that pass. The plan warns with `step-not-built`:

<!-- described, not captured -->
```output
the menu of the shell …: its step explore.visitor.account-login.1 expects the Log in screen (/Account/Login), which no part of this plan builds (authentication is replaced by a decision): no model can make that pass, so it is not this part's own; the part is judged on the rest of the step (the control it clicks and the address it reaches). …
```

The walk then judges the part on the rest of the step. In this example, the menu's link must be there and must reach `/Account/Login`. The line says that the step passes on what is its own, and how many outcomes were not counted. It also lists what was set aside, under **Not this part's**. Some steps are no part's own step:

- a step with nothing else of its own;
- a step that clicks on such a page, even a menu's label;
- a step that does nothing itself and expects to be at such a page.

### What the old shell shows

An old layout often shows more than its controls. For example, it shows the signed-in name beside "Sign out": `<span>@User.Identity.Name</span>`. The System Model records where. The shell's menu part asks for it, beside the table of controls. On the Basic Store sample:

<!-- described, not captured -->
```output
What the old shell shows of the session: the signed-in user's name (`User.Identity.Name`, BasicStore.Web/Views/Shared/_Layout.cshtml:22), shown when signed in. Render it in the menu as text while someone is signed in, and no name for a visitor: read it from the field userName of the answer of GET /api/me, the API's caller-identity seam (the part identity-seam), through the API client. The walk's sign-in steps look for that name on the page.
```

A menu can land before its request asked for the name. CodeLead then reads the rebuilt shell's files, with no model call. They are its layout and every file it imports, by a relative path, the tsconfig's `paths` or `@/`. When no file shows the name, the plan plans the menu again, to be revised in place:

<!-- described, not captured -->
```output
accepted (ev-<ID>) before its request asked it to show the signed-in name the old shell shows (`User.Identity.Name` at BasicStore.Web/Views/Shared/_Layout.cshtml:22): no file of the shell renders the name's field (userName) as text: the menu shows no signed-in name: planned again, to be revised in place
```

Its next request names the files the menu built, and the patch is shown them. See [What a revised part is shown](#what-a-revised-part-is-shown).

When CodeLead cannot tell from the code, the menu gets a note for a person. An example is a name handed to another component.

A step can fail only on that name. For example, the sign-in step lands at `/` and finds no name. The walk says which of a step's expectations failed. The sign-in screen cannot add the name, so it gets no repair round. It is accepted on what regresses, and it waits on the menu. Once the menu shows the name, the run judges the screen again by itself, with no model call. A step that fails on its address as well is repaired as before.

### Where the sign-out goes

The menu's request also says where its sign-out sends the user. CodeLead reads it from the old sign-out action's redirect, and translates it to this application's route. On the Basic Store sample, the old action ends with `return RedirectToAction("SignIn")`:

<!-- described, not captured -->
```output
The sign-out: "Sign out" is a control that calls POST /api/account/sign-out through the API client (…), not a link to a page; once it has answered, the SPA goes to /account/sign-in, where the old sign-out sends the user (GET /Account/SignIn, its redirect at BasicStore.Web/Controllers/AccountController.cs:61).
```

The rule:

- An old sign-out that redirects to the site's root goes to `/`.
- An old sign-out whose redirect CodeLead cannot read goes to `/`. The request then says `the old sign-out's destination was not read`, and why.
- A menu that landed before its request said this is read again, with no model call. When its sign-out goes elsewhere, the plan plans the menu again, to be revised in place.
- A menu that lacks the signed-in name too gets one revision for both.
- When CodeLead cannot tell from the code where the rebuilt sign-out goes, the menu gets a note for a person.

### Where an old redirect lands

One rule says where an address of the old application lands in the rebuild. The endpoint's `redirectTo`, the sign-in's landing and the sign-out's destination all use it. So do the walk's steps.

- **The root stays the root.** The old route table serves its default action at `/`. So `RedirectToAction("Index", "Home")` goes to `/`, and the rebuild goes to `/` too, never to `/home/index`.
- **Values travel with the address.** An old redirect can carry a value, such as `RedirectToAction("Details", new { id = stored.Id })`. The rebuild carries it in the query of the same name, because its screens read their values from their address.

On the Basic Store sample, the sign-in's request now says:

<!-- described, not captured -->
```output
- every signed-in user: the return address the form sent as ReturnUrl when it is an address of this site (…), or / (the site's root, which the screen of home.index serves as well; the old /).
```

A command whose old action saves a client and shows it asks for `{ "redirectTo": "/clients/details?id=…" }`. The words name the old value, `stored.Id`.

The endpoint's request also quotes each old redirect that carries a value, with its file and line. It asks for a test that the answer's `redirectTo` carries the value:

<!-- described, not captured -->
```output
One test calls POST /api/clients/edit so that it succeeds and asserts that the answer's redirectTo is /clients/details?id=… with id (the value of stored.Id) in it, not /clients/details alone: the old redirect carried it.
```

An endpoint can land before its request said this. It may have no step of its own, so no walk judges its redirect. CodeLead reads the rebuilt action, with no model call. When its `redirectTo` is the route alone, the plan plans it again, to be revised in place:

<!-- described, not captured -->
```output
accepted (ev-<ID>) before its request asked it to answer a redirectTo that carries what the old redirect carried: /clients/details?id=… (id from stored.Id, as the old redirect at BasicStore.Web/Controllers/ClientsController.cs:119 carried it): the endpoint's redirectTo at api/Api/Controllers/ClientsController.cs:127 is /clients/details, with no id: …: planned again, to be revised in place
```

- A value written as a segment (`/orders/details/3`) where the rebuild reads it from the query is read as missing too.
- Its next request opens with `(revised in place for its redirect: …)`. When that revision landed and the value is still missing, it is a person's turn.
- When CodeLead cannot read the address from the code (a helper writes it), the endpoint gets a note.
- An endpoint whose old redirect carries no value is left alone.

### What the old model refused

An old action often refuses an invalid form with `if (!ModelState.IsValid) return View(product);`. Its rules are not in the action. They are attributes of the model it binds, often in a data library: `[Required(ErrorMessage = "The SKU is required.")]`.

So an endpoint's request quotes those rules. It reads the bound type in the old repository, and the members the form fills. Each rule comes with its message, its file and its line. The request then asks the endpoint to refuse the same, with the same messages, and its tests to send a form that must be refused:

<!-- described, not captured -->
```output
One test calls POST /api/products/create with sku and name empty and asserts 400 Bad Request with "The SKU is required." in its body, and that nothing was saved: the old form refused it.
```

An endpoint that landed before its request said so is read again, with no model call. When its file holds none of the old messages, the plan plans it again, to be revised in place. Its next request opens with `(revised in place for its validation: …)`. When that revision landed and the file still holds none, it is a person's turn. When it holds only some of them, it gets a note.

The data access keeps the attributes on the ported entities, with their messages. EF Core reads a required member and a string length as the schema. The refusals stay the endpoint's.

### Where a form's refusals are decided

The endpoint decides what a form may not send, as the old action did. So a screen that wires a command sends the form as the old page sent it. A choice the old form left empty stays empty until the user makes it. The screen shows what the endpoint refuses, in the endpoint's own words.

The screen adds no check of its own before it sends. CodeLead reads the old page's source to see what it checked in the browser:

- a validation script it loads, such as `@Scripts.Render("~/bundles/jqueryval")`, in the view or its layout;
- a rule on an input, such as `required` or `maxlength="50"`;
- a script of its own on submit.

Each check found is named, with its file and line, and may stay. When it finds none, the request says so:

<!-- described, not captured -->
```output
The old page checked nothing in the browser before it sent the form (read in BasicStore.Web/Views/Orders/Create.cshtml, BasicStore.Web/Views/Shared/_Layout.cshtml and BasicStore.Web/Web.config of the old application: no validation script, no rule on an input, no script on submit): the page adds no check of its own either, so every submit the old page sent reaches the endpoint, and …
```

The screen's tests then send the form as the old page left it, and assert that the refusal's message is shown.

The walk can send the form as the old page left it, too. The old action can refuse that form, so the walk accepts the endpoint's refusal when the screen shows its words and stays on its page. A screen that hides the words, or goes to another page, still fails its step. See [The walk of a rebuild's part](walk-and-parity.md#the-walk-of-a-rebuilds-part).

A step can expect a request at an old address, such as `POST ^/Orders/Create$`. The walk reads it as the endpoint of the feature whose old route answers that method. The form's own page is often an action that takes any verb at the same address. It no longer hides the command's endpoint, `POST ^/api/orders/create$`.

### A failed call is shown

A page calls the API, and the call can fail: the API refuses it, or does not answer. The person must see that. A catch that does nothing, or only puts a loading flag back, hides the failure. The wiring check names such a catch `silent-catch`.

- **A new screen.** Every screen that reads the API is asked to show a failed call in the page, in the endpoint's own words. Its test makes the call fail and asserts that the page shows it.
- **The shell's menu.** A 401 of the call that asks who is signed in is a visitor. Any other failure is shown, and never taken for "signed out".
- **A part already accepted.** CodeLead reads its files with the wiring check, with no model call. When a screen's page, or the shell's menu, holds a silent catch, the plan plans the part again, to be revised in place. One revision covers every catch of the part:

  <!-- described, not captured -->
  ```output
  accepted (ev-<ID>) before its request asked it to show a failed call to the API: a catch of a call to the API neither shows nor rethrows the failure: web/src/app/clients/index/page.tsx:46 (it calls setLoading(false)): planned again, to be revised in place
  ```

  Its next request opens with `(revised in place for its failed calls: …)`. It quotes each catch, with its file and line, and asks for a test that makes the call fail. When that revision landed and a catch is still silent, it is a person's turn.

A catch that checks the answer's status, and shows or rethrows what it does not expect, is not silent. Two kinds plan nothing, and stay wiring findings in parity. One is a catch in a file that no part of the plan built. The other is a catch in a plain function that every page shares, such as an API client's `getPlayer`. Only a catch that the page or the menu writes itself, in its component, plans its part again.

### When a part's steps change

A part stays accepted only while the walk that accepted it judged its own steps as the journeys write them now. A later stored walk of the tree, in which those steps pass, counts too. Three things can trigger a new check.

- The journeys change. For example, `codelead rebuild journeys --refresh` brings in journeys that begin with a sign-in.
- The plan gives the part new steps. For example, the sign-in's screen now owns the typed sign-in of every journey.
- The proof changes how a step is judged. For example, a new proof can show that the old application disables a button. The plan shows the previous and current answers when both are available. It distinguishes an acceptance that kept no answers from one missing an answer for a particular step. It also flags edited steps.

The plan marks the part for a free check with `steps-changed`. The parts that need it wait. The run judges the part again before spending on it.

- When its own steps pass, it stays accepted.
- When they fail, the plan calls for a revision at the part that owns the step. The judgement offers no repair round. For a proof recheck, the plan shows the recorded answer and the walk's explanation of the failure.

The next composition revises in place what the part built, as for a [reopened part](#reopen-a-part). Its request says why, and quotes the walk's words for the failing steps. The check of accepted parts protects what the part built until its revision lands.

The run judges the part again only once what it needs is there. The note names any part it still needs. Where the reason is known, the run describes the edit, changed proof answer or missing evidence in place of `its steps changed since`. For example, an edited step can produce this note.

<!-- described, not captured -->
```output
Note: clients.details:screen is accepted before, <STEP_ID> was edited (ev-<ID>): the run judges it again by itself, with no model call, before anything that needs it, once what it needs is there (it waits on clients.edit-get:screen (landed, not accepted)); if its own steps fail, it is planned again, to be revised in place.
```

- When nothing planned is ready, the run judges again by itself the landed part it waits on, to learn what keeps it.
- When the run stops before it could judge the part, its last line says so: `<PART_ID> is still to be judged again by the run itself: it waits on …`.

A part's own step can fail because of another part. For example, the step "Save" lands on the client's details page, so it is the details screen's own step. It failed because the edit's endpoint answered a `redirectTo` without the id. When that endpoint is planned again for its redirect ([where an old redirect lands](#where-an-old-redirect-lands)), the details screen waits on it. The endpoint is revised first. Then the run judges the screen again. The screen is not revised for a defect that is not its own.

### What a revised part is shown

A part can be composed again to be revised in place. A person reopened it, its changed steps failed, its contract asks for more, or its endpoint moved. The model must then see what the part built, not guess it.

The part's evidence records name the files its patches changed. CodeLead reads them, keeps the files the tree still holds, and names them in the request:

<!-- described, not captured -->
```output
What it built lives in web/src/components/shell-menu.tsx, web/src/app/layout.tsx and web/src/components/shell-menu.test.tsx. The context below holds these files as they are now: revise them there, and write nothing from memory.
```

The session then hands those files to the patch, as they are now, and says so:

<!-- described, not captured -->
```output
Revised in place (its records' patches, from ev-<ID>): the patch's context holds what it built, as it stands now: web/src/components/shell-menu.tsx, web/src/app/layout.tsx and web/src/components/shell-menu.test.tsx.
```

The rule for what the patch is shown:

- First the files the revision's own words name, then the code, then its tests.
- At most 4 files, and 40,000 characters in all. A file over 30,000 characters is not shown whole.
- A file it does not show whole is still named, as not shown, with the limit.
- A file the part built and someone deleted since is not named.

These sentences only describe where the work lives. The gates owe the patch none of these files, so a revision may leave one of them alone. On a revision, the menu's request no longer says it replaces the shell's navigation, and its tests are the part's own.

#### What a revision is held to

A revision changes what differs from its request, and keeps what already matches. So a file that holds what the part built is never a refusal when the revision leaves it alone. The request's other words may name that file. The plan then lists it as recommended, with the words `it holds what this part built, and a revision in place may leave it alone`. The request-coverage gate owes nothing of it, and says so in a warning:

<!-- described, not captured -->
```output
request_coverage: the request names api/Api/Api.csproj, which holds what this part built: a revision in place may leave it alone, and this patch does (not owed).
```

For example, a sign-in screen is reopened to change one address. Its patch changes the page and leaves the API client module alone. Both files hold what the part built, so the patch passes the check. The build, the tests and the walk then judge it.

Two things stay owed:

- A file the revision's own words name. These are your reason, the walk's words, or the contract's words. That file is what the revision is about, and the request's words for it hold.
- Something new the request asks for. A test file it asks to create is an example.

When nothing differs, the model says so and gives no patch. That is **nothing to change**, and the plan judges the part as it stands. See [Parked parts](#parked-parts).

A revision changes what it built, or a file its request names. A patch can change neither and take lines out of another file. That patch is refused. For example, a model once replaced the rebuild's `.gitignore` by one line:

<!-- described, not captured -->
```output
This part is revised in place, and the patch changes none of what it built (api/Api/Api.csproj, api/Api/Program.cs, api/Api/SampleSeed/schema.sql and 8 more) and no file its request names: it removes 40 lines of .gitignore and adds 1. A revision changes what the part built where it differs from the request; when nothing differs, answer that there is nothing to change, with no patch.
```

A patch outside them that only adds lines is not refused. The build, the tests and the walk judge it.

The retry reads those words. When the model then says there is nothing to change, the attempt found nothing to change.

### The data access

An endpoint can answer the right shape over no data. For example, a list endpoint returns `new List<ClientDto>()`, and its contract test checks only the answer's shape. The walk then passes the step "click Clients" on an empty list.

So the plan has a part `data-access` when two things hold. The manifest's `database` decision gives the new API a database. And the System Model says that old actions read or write it. Every endpoint whose old action reads or writes the database needs this part. An endpoint that reads no data, such as an empty form, does not need it.

How the part works depends on the manifest's decision `dataAccess`. There are two choices.

**`port`, the default for an old application on Entity Framework 6.** The rebuild ports the data access to EF Core inside the new API. The API references none of the old projects, and the old application is not changed for it. The part builds three things:

- an EF Core context of the API's own, the port of the old one, such as `api/Api/Data/StoreContext.cs`. It holds an entity for each table that the plan's endpoints reach. Each entity is mapped to its real table with `ToTable`. The entities go in the folder `api/Api/Data`, one file each or beside the context, as the model writes them;
- the EF Core provider's package, and the context's registration in `Program.cs`;
- with `sample-seed`, the sample database, made at start-up. It is made from copies of the old application's schema and seed scripts. When the old application keeps none, CodeLead writes them (see below).

When the application inherits its user tables from `IdentityDbContext`, check **Identity store** in `schema.md`. It names the context, the provider version, the user and key types, the connection key and the source lines. The identity connection stays separate in a real deployment. CodeLead reads the mapping from source without opening that connection. Check any unresolved provider, connection or mapping and any duplicate table name in SQLite. Once you resolve the question, extract the model again.

For this store CodeLead generates the sample schema even if the old application has SQL scripts. Both resets create empty identity tables in the disposable SQLite file alongside the business tables. Generated rows, copies from pins and recorded samples all leave these tables empty. Register a disposable account through the application for a walk. The next reset removes it.

An old application whose data Entity Framework made often keeps no SQL script. Then CodeLead writes the two scripts itself, from the schema read from the code. `schema.sql` has a `CREATE TABLE` for each table, in SQLite's words. `seed.sql` has made-up rows, as [`codelead seed`](../cli/codelead-seed.md) writes them. CodeLead shows them and asks your yes first. With your yes, they go in the same folder, `SampleSeed`. A note there says that CodeLead wrote them (`made: "codelead"`). The plan's part `data-access` then no longer waits on a person. You can also give your own scripts there, or use a connection instead. See [The sample database's scripts](../extension/modernize-wizard.md#the-sample-databases-scripts).

If the recording used local SQL Server or LocalDB, you can use its rows in an existing rebuild. On Windows, open the recording database in its usual instance. From the rebuild folder, run:

```console
codelead rebuild recorded-seed
```

Check the server and database shown before typing `yes`. If several databases are configured, add `--connection <name>` to select the recording's connection. If the recording moved to another local instance, use `--server <instance> --database <name>` to select its mounted database with your Windows account. The command copies up to 50 rows per table, preserving ids, dates and links to the parents it kept. It reports which rows it left out by count. Identity and credential tables are excluded as whole tables. The walk keeps its generated accounts. The rows that are copied stay on this machine in the Git-ignored `SampleSeed/seed.local.sql`. The next walk restores those rows before every journey. Parts accepted on the previous seed are checked again without a model call.

The copies live in the rebuild, in the API project's folder `SampleSeed`, so the new application builds without the old repository beside it. `codelead rebuild init` makes them. For a rebuild made before, CodeLead makes them when it composes `data-access`, and the part's landing commits them. A note beside them, `copied.json`, keeps where each came from and its hash. The copies keep the statements and leave the comments out. Some seeds write a password in clear text in a statement. Such a seed is not copied: the part waits, and its words say what a person must do. When the old script changes later, the plan says so:

<!-- described, not captured -->
```output
The source's schema changed since the copy: the old application's database/schema.sql is not the file it was (copied as api/Api/SampleSeed/schema.sql at 2026-11-24T12:00:00.000Z). Copy it again: …
```

#### The day reset and the API: one contract

A walk does not restart the API between journeys. So the day reset and the API agree on one contract:

- **The day reset puts the seed back in place.** Before every journey, it drops each table. Then it makes each one again from the copies. It works through SQLite itself, while the API runs. The file is never deleted, moved or replaced.
- **The API makes the file once.** When the file is missing at start-up, the API makes it from the same copies. Once it has started, it never deletes, moves or replaces the file.

The data access's request states the API's half. It begins: "Once the API has started, nothing in it deletes, moves or replaces that file …".

Why not delete the file and let the API make it again? A run did that, and the walk broke. The API kept its open connections to the deleted file, and those still read the old rows. Each new connection made an empty file and answered "no such table". On Windows, a file that SQLite holds open cannot be deleted at all. Putting the rows back in place avoids all three problems. The API's open connections keep reading the same file. The ids start again at the seed's.

The reset needs Node.js 22.13 or later, for its `node:sqlite` module. On an older Node.js, it stops with words that say so, and the walk does not start.

A rebuild made before kept CodeLead's earlier reset, which deleted the file. At the start of every run and `--next`, CodeLead writes that reset again. It recognises its own text, and commits the new script alone, in a commit of its own:

<!-- described, not captured -->
```output
Note: The day reset scripts/reset-sample-seed.mjs deleted the sample database under the running API (…): CodeLead wrote it again to put the seed back in place, through SQLite, while the API runs, in a commit of its own (…).
```

A reset that a person changed is kept as it is. CodeLead's check of the data before every walk then judges it, as [walk and parity](walk-and-parity.md#the-checks-before-a-walk) says.

The manifest of such a rebuild still says the earlier rule in `decisions.database`: `the day reset (run.reset) deletes it before every journey`. CodeLead does not rewrite your manifest. The data access's request reads only the decision's key, `sample-seed`, and its file, and says today's rule:

<!-- described, not captured -->
```output
(the decision: sample-seed: the new API starts on a sample database seeded at start-up (api/Api/sample-seed.db); the day reset (run.reset) puts the seed back in it before every journey, in place while the API runs, so that each journey starts on the seed)
```

A database that is not a file, such as `--database Store`, gets no reset from CodeLead. The database is yours, and a day reset there is your own script in `run.reset`. The contract is the same: the reset changes rows, and the API keeps running.

Before Build and verify spends anything on a request, CodeLead compares the tables the rebuilt API maps with the sample database after the reset. A walk checks again before opening the browser, including the local reset when you chose recorded rows. CodeLead reads SQLite's list of tables, columns and primary keys. It reads no rows for this check. An API test that creates its own database can pass even when the walk's database lacks a whole table.

A mismatch names the table and its context in the API. CodeLead looks up which parts landed the file that declares the mapping. The next run plans those parts again and quotes the mismatch in their requests. Other parts wait without spending an attempt. A revision must pass its tests and a fresh mapping check against the reset sample before a walk. If no landing identifies the owner, CodeLead asks which part owns that file. A run limited to another lane or part leaves the repair for a run that includes the owner.

CodeLead reads the C# declarations and literal mapping calls. A name computed at runtime or a context inherited from a library can prevent that reading. The plan and the start of the run give a short count when the reading is incomplete. See the `sample-mappings` note in `.codelead/run-journal.json` for each affected entity and its mapping site. The run continues. CodeLead checks all known table names first. It still checks public scalar columns it can identify when a relationship leaves other columns uncertain. It skips uncertain columns and checks keys only for entities it could read in full. A new API with no data layer yet can still build its first context. This check applies only to a sample database.

When CodeLead's separate check of the API's HTTP answers refuses a walk, the plan plans `data-access` again, to be revised in place. Its request quotes what the check found. It opens with `(revised in place for the sample database: CodeLead's check of the data after the day reset refused it)`. The plan also reads the API's code with no model call. Sometimes no file of the API names `sample-seed.db`. Then the API reads another database than the one a walk resets, and the part is planned again too. When a revision has landed and the check still refuses, the part gets a note: a person's turn.

#### The tests and the sample database

Ordinarily the contract tests read the same file as the walk: the API's own sample database, in its content root. It outlives a run. A row that a failed test run left is still there at the next run. So three rules keep the tests honest:

- **The gate starts on the seed.** Before a part's gate runs, CodeLead runs the day reset once. The line says `Gate: the sample database put back to the seed first (node scripts/reset-sample-seed.mjs), …`. It does this only with CodeLead's own reset.
- **The check of earlier tests starts on the seed too.** At its start, a run can read the tests of earlier landings. A walk may have left its own rows in the file, such as the recorded rows of this machine. So CodeLead runs the day reset first. It runs only CodeLead's own reset, and only when it is allowed. The line says `Tests of earlier landings: the sample database put back to the seed first (node scripts/reset-sample-seed.mjs), …`. When the reset fails, the run says so first, in the summary and in the ask. A failing test can then come from the rows that were left, and not from the code. Correct the reset before the code.
- **A test's own rows get fresh values.** An endpoint's request asks each row a test arranges to get a value made at run time. This applies to every column the schema keeps unique, such as a SKU. The request names those columns when the schema says them, for example `the schema keeps Products.Sku unique`.

#### How the API uses the kept account store

When you keep the existing sign-in provider and CodeLead can map its tables, the plan includes `identity-store`. It follows `identity-seam` and `data-access`. The seam tells the application who is signed in. The store connects the API to the provider’s tables. Account endpoints need that connection.

In one rebuild, part 3 wrote to three places.

- `api/Api/KeptIdentityStore.cs` defines the provider and maps its rows.
- `api/Api/Program.cs` registers it with the API in one line.
- `api/Api.Tests/KeptStoreContractTests.cs` checks the connection through the API’s test host.

CodeLead checks the mapped tables, columns and keys against a disposable database made from the approved scripts. It runs the test and reads the test result. The test creates an account, links an external login, finds the account again and checks the password. CodeLead checks the rows in the database. It resets the database a second time and checks that the account and login are gone.

Two messages can stop this step.

- **Prepare the approved sample scripts before binding the account store.** Review the schema and seed scripts in the rebuild setup. Approve or supply them and run `codelead modernize run rebuild-init` again.
- **The reset mapping is unverified or changed outside the held account store.** Compare the reset schema with the API’s mappings. Check the table names, keys and columns. Resolve unexpected changes and rerun the check. Never add a substitute table to make the check pass.

An existing rebuild may already use substitute tables. CodeLead puts the affected account pages on hold. Other pages can continue when the mismatch is confined to those accounts. A controller and its tests normally move to the verified provider together. If their files exceed the answer allowance, the first `identity-store-move-…` step moves the controller with its smallest test file. Each remaining test file gets its own step. Every expected test in the files moved by that step must run and pass on the disposable sample. A skipped test stops the move.

The preview totals the files to edit and gives a planning estimate that includes the request and overhead. The final prompt also contains the preflight specification and patch plan, so it can be larger. The preview shows a separate answer allowance based on the patch model’s reply cap. CodeLead reserves at least half the tokens for thinking and estimates two characters of edits per remaining token. A controller that cannot fit with even one test file waits for a smaller request or a higher cap.

If a move needs a missing contract, the rebuild page and terminal show the question once. If the reply contains only prose, CodeLead quotes the opening lines and points to the full reply in the rebuild folder. Read the options there before answering. CodeLead leaves the contract unspecified. The move waits at no further cost, even after a restart. A free run shows the same question. Choose **Answer the account question** or run `codelead modernize reopen identity-store-move-1 --reason "your answer"` in the original project, using the move ID shown. Saving the answer is free. A running or later build can use it and make paid calls within its limits. A change to the verified move inputs also lets CodeLead reconsider the move.

If the model’s reply is cut and its counts show that the request is too big for one reply, the run stops. The session and its cost remain in the record. The cut does not count against the part’s attempts. The same move waits for a changed request or a larger reply cap.

When moving tests, change the host and data setup and remove any condition that could skip a test. Keep the request and assertion lines intact. If the patch changes a test’s behavior, the patch gate lists the affected tests together. Each entry names the file and test and shows what changed or went missing.

Once a fresh scan finds no outside uses, `data-access-remove-substitutes` removes the old types and sets. The full reset and the tests from all the moves must pass. CodeLead can then judge the affected parts again without a paid call.

#### Updating an existing rebuild that keeps Identity

If registration works in the endpoint tests but the walk reports a missing user table, check which database each one used. A test that built its own schema can pass while the first write after a reset fails. These steps apply to a Windows rebuild with `identity=keep` and `database=sample-seed`.

1. **Save the current work.** Stop the run and the rebuilt servers. Review local changes in both folders, including the model output, the rebuild manifest, the journeys and the API's `SampleSeed` folder. Save your edits separately. Keep the ignored files private. Check that the run profile resets only the disposable sample. Leave the old application and real databases untouched.
2. **Read the old application again.** In its folder run `codelead modernize run model`. Check `extractedBy.reading` in `docs/codelead/rebuild/system-model.json` (2 or later). Compare `database.identityStore` with `schema.json`. Check the provider version, context, connection name, user and key types, renamed columns, extra fields and every provider table marked `schemaOnly`. Resolve any question about the mapping or provider before continuing. A real identity store keeps its own named connection in external configuration.
3. **Regenerate the sample and its note.** Review the files named by `SampleSeed/copied.json`. A note already present keeps those scripts in use. Moving just the note leaves the schema looking like one you supplied. After review, move the generated note and its scripts together to a private backup outside the rebuild. Also set aside any `copied.local.json` and `seed.local.sql` together. Preserve any custom SQL for review. In the old application's folder run `codelead modernize answer sampleSeed=make`, then `codelead modernize run rebuild-init`. This stage checks the existing rebuild. Review the regenerated `schema.sql`, `seed.sql` and `copied.json`. Keep the business data the tests need. All provider tables must exist and start empty. If you maintain the scripts yourself, reconcile your changes against the new schema and use `sampleSeed=mine` with your reviewed scripts and no stale note.
4. **Check the recording separately.** If the walk used a recording, run [`codelead rebuild recorded-seed`](../cli/codelead-rebuild-recorded-seed.md) in the rebuild after reviewing the recording source. Confirm that it excluded all identity rows and wrote a fresh local note and seed. Keep both ignored. The tests still use the ordinary reset scripts. Never restore old account rows.
5. **Review the owners’ revisions.** In the old application's folder run `codelead modernize run rebuild`. Follow the [kept account store steps](#how-the-api-uses-the-kept-account-store). Check that registration and sign-in share the mapped store and that their tests use the reviewed schema. Look for any remaining substitute user table, automatic schema creation or migration. Never add an invented table to the sample. Revise a screen only if its contract or heading changed. Keep protected pages, the menu and home in place and judge them again on a fresh walk. Use `--judge-again` for a landed part that needs only a new judgement.
6. **Check the form proof.** In the rebuild compare the journeys with `codelead rebuild journeys`. Review any changes before using `--refresh`. A store change alone leaves the steps unchanged. Keep a matching proof that already records the old answers. [Prove the journeys again](../cli/codelead-rebuild-journeys.md#with---prove-the-journeys-walked-on-the-old-application) if registration or sign-in steps or expectations changed. Repeat the proof too if a form step needs an observed answer under walk rules version 6 or later and has none. Run `codelead rebuild journeys --prove --base <URL>` only against a running, resettable copy of the old application with disposable data. It submits forms.
7. **Verify both resets.** Run the API tests against the ordinary scripts on an isolated file. Register a disposable account, sign in, reset and verify the account is gone. Repeat the setup check with `codelead modernize run rebuild-init` in the old application's folder and walk the revised rebuild under the current rules. Confirm registration and sign-in work after the walk's final reset, including the local seed when present. The API's mapped tables, columns and keys must match that reset sample. A missing table such as `ApiUsers` when the provider maps `AspNetUsers` stops the walk. A “cannot tell” warning leaves the mapping unverified. Make the mappings explicit and repeat the check until it passes.

#### The file is never tracked

The sample database file itself, such as `api/Api/sample-seed.db`, is never tracked. Every walk changes it: its journeys write, and the day reset puts the seed back. A tracked file that changes while the walk runs changes the tree, and no walk can be made. So CodeLead writes its ignore lines into the rebuild's `.gitignore`, under a comment that says they are CodeLead's. It does so at `codelead rebuild init`, and at the start of every run or `--next`. When the file is tracked already, CodeLead takes it out of the index by its path, `git rm --cached -- <path>`. It commits that with the ignore lines, in a commit of its own. The file on disk stays, and the line says so:

<!-- described, not captured -->
```output
Note: The sample database api/Api/sample-seed.db was tracked, and every walk changes it (its journeys write, and the day reset puts the seed back before each one): CodeLead ignores it in .gitignore and took api/Api/sample-seed.db out of the index, in a commit of its own (…); the file on disk stays.
```

#### A landing's commit

A landing commits the part's patches and CodeLead's [generated files](../reference/files-and-folders.md#the-rebuild). The plan carries the lane's claim and renewed heartbeat to other clones. The checkpoint comes before the walk, so its commit can include the previous walk report. The next landing picks up the new report. When a run gives back a lane after a landing or a take-back, the release commit includes the latest walk and the completed evidence records. This saves the last walk and the outcome of a take-back even if nothing else lands. Without a later checkpoint or a release commit, the final walk stays uncommitted. If you edit a generated file by hand, the landing includes that edit too. Corrections to journeys, personal changes to dependencies, the manifest, settings and board cards stay out. A file that the gate made, such as a test run's results, is left out of the commit. The line names it: `Left out of the commit: api/Api.Tests/TestResults, which the gate made (not the patch's): …`.

`codelead rebuild run` commits each landing when it lands. You do not need to set anything: the run turns this on for itself, unless the machine or the run profile sets `CODELEAD_CHECKPOINT_COMMITS`. The commit is on the branch that the rebuild is on. Unrelated edits stay in your working tree and do not stop the commit. A repair round after the landing commits every file that the part's patches changed since its last commit, never the whole folder. So a round whose commit failed is not lost: the next round's commit holds its files too. An evidence record names a checkpoint commit only when its own round made that commit.

git commits a file whole. You may have edited a file and not committed the edit. When a part then changes that same file, your edit goes into the part's commit. The run says so, in its line, in the commit's message, and in the part's evidence record (`edits_before`):

<!-- described, not captured -->
```output
Committed together with edits that were already in it, not yet committed: web/src/App.tsx.
```

An older run did not commit its landings. The next run commits them once it has passed its checks and holds the clone, before its first part, in one commit of CodeLead's. The commit names each part. It holds what each landing's own commit would have held:

- Files created or changed by applied patches, including earlier repair rounds
- Lock files rewritten by the install and files CodeLead wrote for the part
- The generated project documents, knowledge, conventions profile, repository map, plan, layout proposal, approved dependency list and approval, last walk, parity and journey proof
- Notes about accepted changes, setup writes and settled landings
- New evidence records, including staged ones, and records CodeLead completed after a checkpoint. A local note keeps each rewritten record's path and hash. The next landing can include the completed record even after a restart. A later personal edit to a committed record stays out. If the note is missing or unreadable, check the changed record and commit it yourself.

One line says so:

<!-- described, not captured -->
```output
Note: Committed what an earlier run landed and left uncommitted: identity-seam, home.about:endpoint (36 files, commit 5e1a2b3, as the folder holds them now: no record says what they held when they landed). CodeLead checks a finished part again only on code that is saved in a commit.
```

The records of an older run do not keep what each file held when it landed. So those files are committed as the folder holds them now, and the line and the commit's message say so. A landing recorded since keeps it: a file that you changed after it landed is then left out, and named. When two landings name the same file, the newer one decides: a later repair round of a part landed over the earlier one.

Setup writes now keep a record of their files and content. The catch-up commit can include those files even when no part landed. A setup step does not claim a personal edit that was already there. Older setup writes without a record stay unknown.

Once committed, a landing stays settled. A later edit of its files is a change CodeLead has no record of making: it is never committed under the landing's name.

CodeLead checks a finished part again only on code that is saved in a commit. So the run can then check again, by itself, a part that landed in the older run and that no walk judged. It never tells you to commit or discard what CodeLead itself made.

A change CodeLead has no record of making, such as an edit of yours, is never committed by CodeLead on its own. Before **Build and verify**, in approve mode, the program asks you about it on the page. See [The rebuild's own ground](../extension/modernize-wizard.md#the-rebuilds-own-ground). When nothing was answered, a part that the run would check again may wait on such a change. Then the run asks you once, on the page: leave them, commit exactly them as they are, or stop. See [A part set aside](../cli/codelead-rebuild-run.md#a-part-set-aside).

The question lists every file: new or changed, its modification time, and the record naming it, or that no record does. Committing is recommended when leaving the files holds up a check. It records the files without changing their bytes. If you choose Leave, that choice stays across runs until one of the files changes.

A later commit that only records the same content does not change a landing whose file hashes were recorded. Actual content changes still hold up its check. Without recorded content, CodeLead keeps the existing checkpoint checks unless you explicitly accept the present content.

When you choose **Commit them as they are**, CodeLead records your acceptance of each file the commit actually saves. The entry names the answerer, answer time and channel, exact content hash and any landing parts whose records name it. A file with no landing record has the same entry without a part. The commit says **accepted as they are**. This does not assert that older, unrecorded content was unchanged: the accepted bytes become the basis for checking those named landings. A later edit needs another answer. Ignored files, nested repositories and failed commits acquire no acceptance.

An answer given by an older version can be recovered when the stage's evidence links its chosen files to the preceding catch-up commit. The saved commit and current content must agree; a commit message alone is not proof. If that link is missing, the part's ask offers **Judge it as it stands** beside **Reopen**. It lists the files and what is known about them. Choosing judgement accepts those exact committed bytes and checks the part without composing it again. If a file changed after the ask, the answer is refused so you can see its new content first. A running build takes the answer at its next part; after a run ends, the choice starts Build and verify.

If you leave them, and a part later changes one of these files, these changes go into that part's commit. The run names the file when it does.

A lock file is the one exception. When the patch changes a `package.json`, the gate runs `npm install`, which rewrites the lock file beside it. That lock file belongs to the landing, so it is committed with it. CodeLead commits it only when git tracks it and the install rewrote it. The line says so:

<!-- described, not captured -->
```output
Committed with the landing: web/package-lock.json, which the gate's install (npm install --no-audit --no-fund) rewrote for the manifest the patch changed (web/package.json): it belongs to this landing.
```

No request of the rebuild names a path outside it. The old application's files are named by their place there, such as `BasicStore.Web.Data/DAL/StoreContext.cs in the old application`.

Its request shows the old context and entities, as an endpoint's request shows the old action. It also lists the places where the port is not mechanical:

- EF6 named the tables by its conventions, and EF Core takes the set's name. So each entity names its table.
- The keys and relationships of the old `OnModelCreating` are ported one for one. For example, `HasRequired(..).WithMany(..)` becomes `HasOne(..).WithMany(..).IsRequired()`.
- EF Core loads no navigation by itself. So each endpoint uses `Include` for what it reads.
- Nothing creates or migrates the schema, because the old context turned its initializer off.
- A query that EF Core cannot translate runs on the rows read, as the old code does.

A large application has many entities, so one session ports at most eight. The others come with the endpoint that first reaches each one. That endpoint's request shows the entity's old source and asks to add it to the context.

**`same-library`, a person's choice.** The rebuilt API references the old application's data library and reaches the data through it. The part adds the reference, registers the provider by code and registers the library's context. Sometimes the old application stands in the way. Its library may target the .NET Framework alone, such as `net48`. Or its context may read its connection only by name from `Web.config`. Then the part waits, and its note says what to run in the old application's folder:

<!-- described, not captured -->
```output
The data access cannot be built as the old application stands: BasicStore.Web.Data targets net48 only, which an API on net10.0 cannot reference: in the old application's folder (../basic-store), codelead modernize run in-place runs T1 for the rebuild …
```

The Upgrade in place stage then runs [T1](transforms.md) on that library, under the old application's pins. See [the eight stages](the-eight-stages.md#4-upgrade-in-place).

[`codelead rebuild init`](../cli/codelead-rebuild-init.md) writes the decision. You can also answer `dataAccess=port` or `dataAccess=same-library` with `codelead modernize answer`. A rebuild made before the decision existed records none. The plan then reads it as `port` when the old application is on Entity Framework 6, and says so in a line:

<!-- described, not captured -->
```output
The manifest records no data-access decision (a rebuild made before it existed): the old application is on Entity Framework 6, so the plan reads it as port: …
```

CodeLead also reads each rebuilt endpoint's code, with no model call. With `port`, it looks for the API's own EF Core context in the action, or in a member of the controller that the action calls. With `same-library`, it looks for the old library's context or types. An endpoint that reaches neither is **accepted on its contract, and it reads no data yet**. The part's `Data` line in `rebuild-plan.md` says so:

<!-- described, not captured -->
```output
- Data: the old action reads Clients; accepted on its contract, and it reads no data yet (api/Api/Controllers/ClientsController.cs:33)
```

Once `data-access` has landed, the plan plans such an endpoint again, to be revised in place. Its request opens with `(revised in place for its data: it was accepted on its contract and read no data)`. It quotes the stub's first line, and it asks for a test of a row that the seed holds. An empty answer then fails the test. When a revision whose request asked for the data still reads none, the part gets a note: a person's turn.

With `port`, the revised endpoint's request says it reaches the same rows over the same database, through the rebuild's EF Core context. It no longer says "the same library calls".

An endpoint's request also quotes what the old action uses and its quoted lines do not declare. Examples are a constant of its class, a static field, and another type's constant, such as `Order.Placed`. Each one comes with its declaration, its file and its line, at most six of them. A value that the old configuration gives is said as such, with what `Web.config` sets. For example:

<!-- described, not captured -->
```output
LowStockBelow (BasicStore.Web/Controllers/HomeController.cs line 14):
private const int LowStockBelow = 5;
```

A field that holds a dependency, such as the data context, is never quoted: the API has its own.

A screen judged while its endpoint read no data is judged again by the run itself, with no model call. When its own steps fail then, it is planned again, as [when a part's steps change](#when-a-parts-steps-change).

A screen's own step may need a row that an empty list cannot give. For example, the step clicks "Edit" on the clients' list, and the list's endpoint reads no data yet. CodeLead reads, with no model call, that the old view writes this control once per row. Such a step is owed to the data, and no repair round runs for it. The acceptance line says `it needs rows that clients.index:endpoint does not read yet`. The screen waits on that endpoint. Once the endpoint reads the data, the run judges the screen again by itself. When CodeLead cannot tell whether the step needs a row, the line says so, and the step is judged as before.

The plan says the count at its top, so that the accepted parts never overstate:

<!-- described, not captured -->
```output
Data access: of 17 endpoints whose old action reads or writes the database, 0 read the data in the code; 17 are accepted on their contract and read no data yet (home.index:endpoint, clients.create-post:endpoint, clients.details:endpoint and 14 more); the part data-access is planned.
```

An endpoint that reads no data is never finished. The run takes it as work left, and the run summary, the stage and the audit pack say the same count.

### The user directory

A **user directory** answers one question: is this account and this password right? The old application has one. For example, the Basic Store's sign-in reads a row of `Users` and calls `PasswordHasher.Verify`.

The sign-in part builds a stand-in directory, `FakeUserDirectory`, for Development and the tests. Its accounts come from configuration, not from the database. So with `--identity keep`, the plan adds the part `user-directory`. It builds the real directory, `UserDirectory`, behind the same interface, `IUserDirectory`.

The part needs two others: `data-access`, because it reads the accounts through the rebuild's data access, and `sign-in:endpoint`, which declares the interface. It waits until both have landed.

**The password check is read from the old code, never invented.** CodeLead reads it with no model call:

1. It finds the call of the old sign-in action that passes the typed password, such as `PasswordHasher.Verify(model.Password, user.PasswordHash, user.PasswordSalt)`.
2. It finds where the old repository declares that member, and quotes its file whole.
3. It checks that the old check calls nothing but .NET's own base library, such as `Rfc2898DeriveBytes` and `Convert`.

The part's request shows the old sign-in action and the old check's source. It asks for a port that gives the same answer for the same stored hash and salt. That means the same algorithm, the same iteration count, the same key length, the same encoding and the same comparison. A default of the old framework is written out. For example, an old constructor called without a hash algorithm takes HMAC-SHA1 on the .NET Framework.

When CodeLead cannot read the check to its source, the plan has no `user-directory` part. For example, the old sign-in calls `Membership.ValidateUser`, a membership provider set up outside the code. Other examples are a library with no source here, or a directory of the operating system's accounts. The note on `sign-in:endpoint` then says what was read and what was not:

<!-- described, not captured -->
```output
No part of this plan builds the directory that checks a password outside Development and the tests: … the old sign-in's password check cannot be read to its source, so the plan builds no directory of its own: CodeLead never invents a password check. Read: the old sign-in action Account.SignIn (…); the call that checks the password, `Membership.ValidateUser(email, model.Password)` (…). Not read: Membership.ValidateUser is not declared in the old repository …
```

It is a person's turn: port the check and record it in the manifest under `decisions.identity.directory`.

**How the two directories are chosen at start-up.** `Program.cs` makes the choice once, and a test can see it:

- In Development, the stand-in directory stays, unless the setting `SignIn:Directory` is `real`.
- In every other environment, the real directory is registered, and the stand-in never is.

**Roles.** The real directory answers the roles the old application gives a user. When the old application names no role, as the Basic Store does, it answers none. An account without roles still signs in.

**The proof, with no password in the repository.** CodeLead never writes a password into a request, a file, a log or a record. So the part's tests make their own rows:

- A test inserts a row for a made-up account, its hash made by the port from a made-up password. That account signs in.
- A wrong password and an unknown account are refused, with the old refusal's words.
- A copy of the old check's own source, in the tests, verifies what the port makes for 20 made-up passwords.

Then the part's walk proves that a real account signs in. CodeLead starts the API in Development with `SignIn__Directory=real`, and gives the stand-in no account. Its own sign-in check then signs the walk's account in, with the password from the walk's credentials only. Only a 2xx answer passes. Two more checks follow, each with a password made at random and never written:

- the walk's account with a wrong password must be refused (401 or 403);
- an account that no database holds must be refused too.

So a directory that signs every account in fails its walk. The acceptance line says which directory the check went through:

<!-- described, not captured -->
```output
Acceptance (walk r0): accepted. … CodeLead's own sign-in of the walk's account <ACCOUNT> went through the real directory UserDirectory before this walk, and it refused a wrong password and an account no database holds (…).
```

Every other walk stays on the stand-in directory. Once the part is accepted, CodeLead records the directory in the manifest, with `builtBy: "user-directory"`. The note "a build for production signs nobody in" then goes. The plan, the run summary, the stage and the audit pack say what was built and how it was proved:

<!-- described, not captured -->
```output
User directory: the part user-directory is accepted (ev-<ID>): UserDirectory behind IUserDirectory, its password check ported from PasswordHasher.Verify (…). Proved by its contract tests … and by its walk (ev-<ID>): …
```

With `--identity drop`, or a directory a person recorded, there is no such part.

### Lanes

The parts are grouped in **lanes**: first the **foundations**, then one lane for each area of the application. A lane's **chain** is its longest line of parts that wait on each other. The **critical path** is the longest chain of the whole plan.

A run claims a lane, not a single part. Two clones of the rebuild can run two lanes at the same time, each with its own walk database. A lane that another clone claims is passed by.

### The dry run

Before a real run, check the plan in two ways. Neither calls a model.

- `/modernize --transform T9 --next --dry-run`, in the rebuild's chat, composes every planned part and checks each quote and name against the code. On the Basic Store sample it ends with `Dry run: 68 parts composed (17 as if a prerequisite the plan plans had landed), 325,919 characters in 68 requests; 35 mismatches; 0 refused. Not composed: 12 dropped.`, with no part refused. Before the first part lands, a mismatch usually means a file that a part creates and that is not there yet.
- [`codelead rebuild run --dry-run`](../cli/codelead-rebuild-run.md) checks the run profile. It checks that each role's model server answers, that the walk has its passwords, and that the plan has no blocker.

> [!NOTE]
> A part waits on a real-time channel only when its old action pushes to clients through a hub, for example with `Clients.All.<method>(…)` or an `IHubContext`. A data set that happens to be named `Clients`, such as the Basic Store's `db.Clients`, is data, not a channel. So the dry run refuses none of the sample's parts.

A circle among deferred journey checks is a **plan blocker**. It names the parts and explains the way out. Correct the journey or model if its ownership is wrong. Otherwise, reopen the page whose missing control needs work. Repeating the waiting part cannot resolve the circle.

When no part of the kind holding the waiting work can run, the run says so immediately. Its lines and the rebuild stage card show why. It gives the waiting count and chain even if unrelated endpoints can still run. A successfully accepted provider's pending journey checks are not added to its dependents' waits.

An application's server that fails to start for an acceptance walk is tried once more on the same tree. A second failure keeps the actual build/start error and log, or the readiness timeout, in the evidence and run lines. A held port is still refused without a retry or stopping its owner.

For a read-only comparison, run `npx tsx scripts/replayDependencyWaits.ts <supplied-folder> --before <baseline-codelead-checkout>` from the changed checkout. The supplied folder contains `old-application/feature-map.json`, `rebuild/journeys.json`, `rebuild/rebuild.json` and `rebuild/evidence/*.json`. Optional `old-application/system-model.json` and `rebuild/walk.json` add the model and observed failing page. Missing evidence is reported and never guessed; a missing model retains the plan's blocker. The JSON lists before/after states and needs, blockers and waiter counts. It forecasts the next ten choices, assuming each succeeds without new findings. It reads no original source tree and makes no model call.

## The unattended run

[`codelead rebuild run`](../cli/codelead-rebuild-run.md) runs the plan with no person. The Rebuild stage runs it on every lane. For each part whose needs are met:

1. **Compose**: a session asks the model for the part's code, as [`/implement`](../chat-commands/implement.md) does.
2. **Validate**: the gate of the rebuild builds the API and the web application, and runs their tests. A command that runs out of time is retried once. Test timeouts and workers that did not start are retried before repair when no other failure was reported. A plain Vitest command retries the named files with one worker. Other commands keep their original arguments. If a test in a file this patch changed still times out on that retry, it goes to repair.

   When a patch adds or changes C# tests, CodeLead requests a fresh TRX report from `dotnet test`, including when the template runs it through `npm run api:test`. The validation notes show how many tests passed, skipped, failed or went missing in each changed file. A skipped test the patch added or changed keeps that part unproven, even if another test in the same file passed. An unchanged skip stays in the count. CodeLead keeps the patch and compares repairs against the original version.

   Use the choices on the page or run one of these commands in the old application's folder with the identifier printed for that test. Then start the next run.

   - After fixing the setup, choose **Check again for free** or run `codelead modernize answer rebuildTest=check:<id>`. This also cancels a pending test repair for the part.
   - Choose **Allow this exact skip** or run `codelead modernize answer rebuildTest=allow:<id> "reason=why this test may skip"`. Recording it is free. It covers only this part, file, test version and platform. A skipped test stays in the count with the reason.
   - Choose **Request test repair** or run `codelead modernize answer rebuildTest=repair:<id>`. If the same test still skips, the next run can spend a model call under its limits to repair that test.

   **Tests of earlier landings.** A rebuild run can check the declared API tests once across previously accepted parts, including in Free work only. The summary groups results by file and names the outstanding tests. Earlier acceptances stay in place. If an account move will check a particular test, the summary names that step. The test still has to pass during the move. For other confirmed skips, the original owner gets the same three choices above. If the checkpoint cannot establish who changed the test, CodeLead shows a warning.

   **When an earlier test fails**, the run goes on and the acceptances stay. The run says it in its output, in the summary, and as one ask on the page for all the failing tests. For example: `1 test of earlier landings fails on the code as it stands, in 1 file: Api.Tests.OrdersContractTests.Index_returnsOrders.` The ask also gives the command that shows each failure. With CodeLead's sample database, run the day reset first, then the tests: `node scripts/reset-sample-seed.mjs`, then `npm run api:test`. Correct the code or the test, then start the run again. The next run checks the tests again for free, and the ask goes when they pass. When a new part lands in the same run, the run owes the failing tests another reading, before its next part. Until then, and when the run ends first, the ask stays and says `These tests were read before the last landing and not again since.` A part that is only judged again causes no new reading.

   CodeLead saves the checks in `.codelead/earlier-tests.json` in the rebuild folder. It reuses the results while the code, profile, platform and recorded inputs stay the same. It never reuses a failure. Choose **Check again for free** after correcting an external service or other setup outside the project.

   A possible skip in the source is a warning. If the runner has its own report settings or CodeLead cannot match results to methods, the affected result is unknown. A warning alone leaves the part free to proceed. A separate, clearly matched skip still counts. The account moves described above still require every expected test to run and pass on the disposable sample.

   If the gate still cannot finish, the patch stays applied and is saved as a pending checkpoint when checkpoint commits are enabled. This is not a successful landing. The next run validates the saved patch before composing anything for that part, keeping its original acceptance baseline. When that baseline was walked under earlier walk rules, it is not used. The gate runs all the same, and the part is judged as the tree stands. Its verdict then says that regressions are unknown. Original file contents are kept for undo if a later real failure exhausts repair. If the pending patch was committed, its undo gets a new commit naming that checkpoint, so the next part can start cleanly. Later landings of other parts may change its files, such as a shared controller. When every such change is CodeLead's own and recorded, or one you accepted, nobody is asked. The run names the files and the parts that changed them. Then the gate runs on the tree as it stands, with no model call. The part is judged with no walk before it, and its record names those changes. An undo never puts such a file back over another part's work: it leaves the file and names it. A run that did not retry the gate shows its own reason, never the earlier timeout. The local saved context is ignored by git. Repeated affected parts stop the run at its `notBuiltInARow` limit with the runner's timeout line. With commits off, the run stops at the first uncommitted pending patch.

   Any other later edit to its files is named, and so is a saved context that was redacted. Then the run asks you, with two answers. **Check it as it stands** runs the gate at the next run, on the tree as it is, with no model call. The part is judged with no walk before it. **Take it back and compose it again** puts back each file that still holds what the patch wrote, in one undo commit. A file changed since is left as it is and named, with the landings that changed it. The ask then stays open. After a clean take-back, the next run composes the part again. The same answers work from the old application's folder:

   ```sh
   codelead modernize answer 'rebuildKeptPatch=check:<part>'
   codelead modernize answer 'rebuildKeptPatch=take-back:<part>'
   ```

   A command or worker timeout, or a test timeout in an untouched file, never pays for repair or unapplies the patch. An assertion or compiler failure on the retry still reaches the normal repair path. A diagnostic does not permit repair to edit another part's planned or landed files. A shared file is allowed only when the current part also owns it. The output distinguishes a command that could not start, a command stopped at its time limit, and test or worker timeouts. A stopped command shows elapsed time and its limit, without an exit code.

   A test that fails without the patch is not the patch's failure. When a gate fails only in test files the patch did not touch, the run takes the patch back and runs those files once more. If they fail again, the attempt costs no repair and does not count toward parking the part. The run names the failing files and the parts that own them, and takes no other part until those tests pass.

   A repair or an intervention whose gate does not pass is taken back. If such a round was left in the folder, the next run restores the committed files first. It restores a file only when the file still holds exactly what that round wrote, and it keeps a copy of those bytes. A file changed since is left alone and named for review. Such a file is never offered to you as a change to commit. A round that was committed with a passing gate is never taken back by the run. Later work may rely on it, even when the refusal that led to it no longer stands. The part is judged as it stands.

   A part that was accepted, and that a check under changed walk rules does not accept, is not sent to a stronger model. It is built, and the fault may not be its own. The run asks you, with what the walk refused.

   The patch check refuses a part’s patch if it changes CodeLead’s own records of the rebuild or any file in the old application. When the request names a file only to read it, the patch can leave that file alone. If the check refuses three patches in a row for the same reason, CodeLead stops trying that part and asks you what to do next.

   A screen's patch may add a request to an address that no endpoint of the plan serves. The patch check then names the address and the plan's endpoints. It is a warning: the walk decides.
3. **Walk**: [the walk](walk-and-parity.md) follows the part's steps of the journeys on the running application.
4. **Judge**: the part is accepted, repaired, or parked. A part whose own step waits on another part's page is accepted on what regresses, as [above](#a-step-has-two-ends).

A part with no step of its own, such as an endpoint, is accepted on what regresses: no step that passed before fails. Its acceptance line says what the walk exercised when some steps fail or are blocked:

<!-- described, not captured -->
```output
Acceptance (walk r0): no step of the journeys covers this request; nothing that passed before fails, in a walk where 9 steps pass, 9 fail and 21 are blocked: none is this part's own; accepted on what regresses, and to be judged by its own steps when the journeys reach it: first walked with clients.create-post-3.
```

The run then says `accepted on what regresses (no step of its own yet)`, and never `accepted at the first walk`. The run summary counts the two kinds of acceptance apart.

"Nothing that passed before fails" considers every step. A failure proved to belong to another unfinished page is deferred to that page, even if it passed before. The recorded page evidence keeps the next plan consistent with the judgement. Otherwise the existing regression rule holds. A step of another part, landed and not accepted, that passed before this change and fails after it is this change's regression. See [what a regression is](walk-and-parity.md#the-walk-of-a-rebuilds-part).

When a check fails, the **model ladder** decides what comes next. First repair rounds on the compose model. Then the part moves to a stronger repair model. Then an intervention: an agent on a frontier model takes the part over once, within limits of turns, minutes and dollars. When that fails too, the part is **parked** for a person, and the run continues with the next part. See [Use a stronger model for repairs](../how-to/use-a-stronger-model-for-repairs.md).

Sometimes nothing planned has its needs met, and the planned parts wait on a part that landed and was not accepted. Then the run judges that part again by itself first. It makes no model call and offers no repair round. The judgement's record says what keeps the part. For example, CodeLead's own sign-in check refuses the walk's account. The next plan reads that record and plans the sign-in's endpoint again, with no person. The run does this once for each landing.

The run stops at the end of the plan, at a cap, when the file `.codelead/STOP` appears, or on Ctrl+C. At the parts cap, the part that is running finishes first. Stop, Ctrl+C, the time cap and the cost cap are read inside the part too. The model call in flight finishes, and no further paid call starts. See [What a part stopped inside looks like](../cli/codelead-rebuild-run.md#what-a-part-stopped-inside-looks-like).

### When no walk can run

Some walks cannot run for a reason of the machine, not of a part. For example, the reset before the first journey fails, or the browser driver is missing. A server that does not start is not such a reason: the tree's code can be its cause. Then no part can be accepted. The run stops after that session, with its reason, and what it built so far is kept:

<!-- described, not captured -->
```output
The run stops: no walk can run (walk failed): the reset before the journey clients-list failed (run.reset.command): node exited with 1: No note of the sample database's scripts at api/Api/SampleSeed/copied.json: nothing to put back. No part can be accepted until a walk runs: the run stops here, and what it built so far is kept.
```

The Rebuild stage then waits with the card "The rebuild run stopped: no walk can run". Its safe button is **Go on with what is built**. When the sample database has no scripts, the recommended button is **Write the sample database's scripts**. A walk that ran and failed on the part's own work is not such a stop: that is the part's judgement, as before.

Before a run starts, the program also checks the rebuild's own ground. It checks the sample database's scripts and the parts that wait on what only a person can give. It runs the walk's reset once. See [The rebuild's own ground](../extension/modernize-wizard.md#the-rebuilds-own-ground).

The run's builds reuse no MSBuild worker process: the run sets `MSBUILDDISABLENODEREUSE=1` and `DOTNET_CLI_USE_MSBUILD_SERVER=0`, unless your machine sets them. A worker that lives on keeps the build's output pipes open, and with them the run's own process.

> [!WARNING]
> The run calls models for every part, and answers `Apply this patch?` itself. With a paid provider, every part costs money. The caps of a new rebuild are 12 parts, 20 US dollars and 480 minutes, with 8 repair rounds for each session. In an earlier rebuild of another application, one part cost about 0.55 US dollars to compose and accept.

### What an accepted part built stays built

A later part must never undo an accepted part. Before any patch lands, the patch check checks it against every accepted part of the plan. It refuses a patch that:

- removes an endpoint that an accepted part built;
- removes the page or the route of an accepted screen;
- removes a test that an accepted part added, or changes what the test sends or asserts.

The refusal says what the patch breaks, and how to add the change beside it. The model gets these words for its next patch. This holds for every patch: the first one, its retries, every repair round and the intervention.

A repair can pass its build and tests and still break another part. When a step passed before the repair and the walk confirms that regression on recheck, CodeLead takes the round back. The attempt counts, and the next repair gets the names of the steps it broke. This also applies on the stronger repair rung. During an intervention, a confirmed regression ends the tool calls and sends the change back through the restore step. If a file has been edited since the round wrote it, the rebuild preserves that edit and stops with the reason.

When the turn ends without acceptance, CodeLead checks whether another part still has a confirmed regression against the walk before the first change. If so, it restores the files the turn wrote, including its initial change, before the next request starts. The evidence lists the landings it reversed and the steps that broke. An intervening commit or an edit to a file that needs restoring stops the take-back. Edits outside those files stay in place.

If a previous run kept rounds that broke another part, the rebuild waits for a decision. **Take its rounds back** restores the files to their original landing in one undo commit. Git checks each affected file against its recorded checkpoint using the repository’s line-ending and filter settings. A later edit or an unrelated commit on an affected file stops the undo and names the file. The next run checks previously accepted parts on the restored tree without a model call. **Keep it and revise** keeps the files and reopens the part for revision.

The same choices are available from the old application’s folder. Use the part and evidence record shown with the decision.

```sh
codelead modernize answer 'rebuildRegression=take-back:<part>@<record>'
codelead modernize answer 'rebuildRegression=keep:<part>@<record>'
```

For example, the part `clients.create-get:endpoint` builds `GET /api/clients/create`, and its walk accepts it. Later, the part `clients.create-post:endpoint` builds `POST /api/clients/create`, at the same path. Its request already says how:

<!-- described, not captured -->
```output
The API already answers GET /api/clients/create (the part clients.create-get:endpoint, in ClientsController): add the POST as a second action beside it; that action and its tests stay as they are.
```

A patch that replaces the GET action with the POST action is refused before it lands:

<!-- described, not captured -->
```output
accepted_parts: the patch breaks what the accepted part clients.create-get:endpoint built (ev-…): it removes GET /api/clients/create (after it, no action of the API answers it; …/ClientsController.cs declared it at line …, the action Create()); it changes what 2 tests the part added in …/ClientsCreateGetContractTests.cs send (…: GET /api/clients/create becomes POST /api/clients/create). POST /api/clients/create is another endpoint than GET /api/clients/create, which the part clients.create-get:endpoint built and its tests prove: add a second action and a new test file; leave Create() and ClientsCreateGetContractTests.cs as they are.
```

A patch that adds the POST as a second action, with a test file of its own, passes. The GET action and its tests stay as they were.

Two more rules:

- **A part that landed and is not accepted yet** is warned for, not refused. Its work is not proven yet, and a later part may be the one that fixes it.
- **An accepted part whose endpoint, screen's route or tests are gone from the code** is accepted no more. This can happen after a person's own `/implement` in the rebuild: the check warns for it, and does not refuse it. The plan plans the part again, to be rebuilt. It names the part whose landing removed the work, when the commits tell. That other part keeps its own state, with a note. The run says it before it starts: `Note: <PART_ID> is accepted no more (<RECORD>): …; it is planned again, to be rebuilt.`

What a part is held to is its **baseline**: the tree that its acceptance judged.

- A part accepted at its own walk is held to its last checkpoint.
- A part accepted when the run judged it again, on a tree that moved since its landing, is held to that tree. For example, another part's repair gave the Edit links of `clients.index:screen` their id, before the run accepted that screen. That changed test is what the screen is held to.
- So a part is never accepted and planned again in the same breath, for a change that came before its acceptance.
- A landing is named only when its own commit broke the work: it held at the commit before the landing, and not after it. When no landing of the rebuild did that, the plan says `a change made outside the rebuild's parts`.
- Two parts that share a file cannot plan each other again in a loop. Each is held to the tree that accepted it, and the check refuses a later patch that breaks the other.

#### Two parts that share a page and its test file

Some parts share a page and its test file. For example, one part shows a form, and another wires its submit. A revision of the first must change tests that the second added. Refusing that would leave the first part stuck for good.

So a part revised in place may change what another accepted part's tests send or assert. Three things must hold:

- the part is revised in place: a person reopened it, or the plan planned it again;
- both parts built the file: the revised part's own landings changed or created it too;
- its request says so. CodeLead writes that sentence itself: `web/src/app/orders/create/page.test.tsx also holds tests the accepted part orders.create-post:screen added (…), because both parts built it. Where this revision changes what the code sends or shows, those tests may follow it: …`.

No test may be removed, and no endpoint or page. Those stay refused. The patch check says what it allowed, as a note:

<!-- described, not captured -->
```output
accepted_parts: allowed: the patch changes what 3 tests the accepted part orders.create-post:screen added in web/src/app/orders/create/page.test.tsx send (…): this revision of orders.create-get:screen may, because both parts built web/src/app/orders/create/page.test.tsx and its request says those tests may follow it; the run judges orders.create-post:screen again on the tree this landing leaves, with no model call.
```

Then the run judges the other part again by itself, on the new tree, with no model call. When its walk accepts it, both parts are accepted. When its walk refuses it, it is your turn, and its note says why. Neither part is composed again for it, so the two never loop.

### A part no walk judged

A part can land while no walk can judge it. For example, a file changed under the walk, and its record says `not walked (tree-changed)`. Such a part is **landed, not walked**.

Once a walk of the tree is made after that landing, the run judges the part again by itself, with no model call. It reads the part's own files first, the ones its records' patches name:

- When they are unchanged since its landing, the part is judged as it stands in this tree. It is walked as its landing would have been, and its record says `unwalked`.
- When one of them changed since, nothing is judged. The run says which files changed, and by which commits or landings. The part waits for you:

<!-- described, not captured -->
```output
No walk judged data-access's landing (ev-<ID>): its acceptance was not walked (tree-changed: the code changed while the walk ran, so no single tree was walked), and its own files changed since that landing (api/Api/Program.cs, by ev-<ID> of user-directory at <COMMIT>): the tree now holds something else than what landed, so it is not judged as it stands. A person can reopen it: /modernize --transform T9 --reopen data-access --reason "<why>" composes it again, revising in place what it built; when its composition finds nothing to change, the run judges it as it stands. Nothing was walked or written.
```

You can ask the same judgement yourself with `--judge-again <PART_ID> --reason <WHY>`. A reopened part is judged by its next composition instead. When that composition finds nothing to change, the run judges the part as it stands, even when its files changed since. The composition read them as they are now.

A previous judgement does not replace the landing's file history. Later checks follow it back to the landing, even through several judgements. They compare the files with that landing's recorded content, explicitly accepted content, or checkpoint. Work on unrelated files does not stop the part from being judged again or reaching its repair rung. A later personal edit to its own files still needs acceptance or reopening; the refusal names the files.

### A part refused for what is gone

A part can land and be refused for a cause that was not its own. For example, an index endpoint's walk found `refused-read … 500 … no such table`, because a database file was deleted under the running API. That cause is fixed since. The part stays **landed, not accepted** until something judges it again.

The run judges it again by itself, with no model call and no repair round, when all of these hold:

- A stored walk of the tree as it is now was made after that judgement.
- In that walk, each own step that failed passes, and each step that regressed passes.
- No finding it was refused for is at its step in that walk.
- Every own step the plan gives it now passes in that walk.
- Its own files stand as it left them: unchanged, or changed only by other parts' landings, with its own lines still there.

The run says why, then judges it:

<!-- described, not captured -->
```output
clients.index:endpoint (endpoint: GET /api/clients/index), part 13 of 45: judged again by itself, with no model call (its walk (ev-<ID>) did not accept it for what the walk of <TIME> no longer shows (the finding refused-read at clients.edit-post-3: …): judged again by the run itself as it stands, with no model call or repair round, when its own files stand as it left them).
```

- One judgement per stored walk. When it refuses the part, its record says what keeps it, and the part stays a person's turn.
- A part whose reason is still in the walk stays as it is.
- When a commit that no landing made changed its files, the run does not judge it. It says so, and names `--judge-again` and `--reopen`.

### Parked parts

A parked part is a card on the rebuild's board, with the reason. It is your turn. Read the card, then fix the part by hand, or plan it again with `/modernize --transform T9 --reopen <PART_ID> --reason <WHY>`, and run again. See [`/modernize --transform T9`](../chat-commands/modernize.md#--transform-t9).

A part is parked after 3 attempts that did not land, by default. It is parked at once when the patch check refused two attempts in a row with the same problems, on the same request. A third attempt would meet the same check. The reason then says `the patch check refused the same change twice: <problem>`. See [Run profile](../reference/run-profile.md#the-keys-of-run).

Sometimes the tree already holds what a part asks for. An earlier part's repair built it, for example. The model then says so, and gives no diff, or a patch that changes nothing. An answer that wraps no file in its file block counts as no diff too. CodeLead records that the attempt found **nothing to change**. The session's last words say so, and never ask you to change the request:

<!-- described, not captured -->
```output
Implementation stopped: nothing to change.

Reason:
The model found nothing to change ("No content changes are required."): what this part asks already stands in the tree, so no patch was applied. The request is not at fault.
```

The plan then judges the part by the stored walk of the tree as it stands, with no model call:

- When the part's own steps pass, it is **present by the walk**. For a page, that also needs evidence from its own page: a successful document response, or a unique heading or successfully used control there. An address alone, a shared menu word, or another page does not prove it exists. An unexpected refusal on its own route prevents this state; an older page marked satisfied on a passing walk with a 404 is planned again. The run says `satisfied: present by the walk of <TIME>: …`, and composes it no more.
- A failure already present on another part's page belongs to that owner in every plan state. If the walk before the change passed or got further, the new failure belongs to this change and repair is offered. Without a baseline that tells, a refused document belongs to its owner. A missing control is also the owner's unless its work stands: accepted, landed and not walked, or present with observed page evidence. For standing work, the unclear baseline keeps the failure with this change. Unknown pages, ambiguous controls and disagreements between current walks keep the failure with the visiting part. Authentication challenges remain separate.
- After a repair or intervention returns no patch, the next plan rechecks ownership in the current walk. This happens before another model or manual repair is requested. A page the run marked present without a landing can be planned again automatically; a landed or person-declared owner still needs that owner's reopen. The same old walk cannot renew the retry after a newer failed composition.
- Old-application paths in composed rebuild requests are source references when they exist only in the manifest's source repository. Both request coverage and planned-file checks exclude those references. Same-named files in the rebuild and ordinary requests retain their obligations.

For a read-only ownership replay, run `npx tsx scripts/replayPageOwnership.ts <supplied-snapshot-folder>`. Supply `old-application/feature-map.json`, optional `old-application/system-model.json`, `rebuild/rebuild.json`, `rebuild/journeys.json`, `rebuild/walk.json` and `rebuild/evidence/*.json`. It prints each failing own step's observed page, owner and classification, plus the resulting part states and observed presence. It reads only those JSON files and does not open a source repository or call a model.

- A part with no own step, whose work stands from a landing before, is judged as its acceptance always is. The run judges it again by itself, with no model call: what regresses against the walk before, and its own checks. For example, the user directory signs in through the real directory again.
- When its own steps do not pass, the part is parked after that one attempt. The reason says what the walk says:

<!-- described, not captured -->
```output
parked after 1 attempt that did not land (the last: ev-<ID>, the model found nothing to change ("…both files already satisfy every requirement…"), and the walk of the tree as it stands (<TIME>) does not pass its own step: products.create-post-5 fails (on /products/index, expected ^/products/create$ (clicked "Add the product"))): a later rule or a person reopens it
```

#### A parked part's words

The line above is the plan's own: its table and the run's lines keep it whole. On the page, and in the ask of the run's summary, a parked part says what happened in one plain sentence first. It never shows a model's raw output, or an evidence id, in that sentence. By its cause:

| Cause | The sentence |
|---|---|
| The check could not read the model's answer, the same way twice | CodeLead could not read the model's answer for this part, twice in a row. |
| The check refused the same change twice | The check refused the same change twice. |
| The change did nothing, twice | The change did nothing, twice. |
| The model found nothing to change | The model found nothing to change in this part. |
| The model's own answer could not be used: two preflights in a row the same way on the same model, or the plan's number of patch calls | The model wrote no usable answer for this part, twice in a row, on qwen/qwen3.6-35b-a3b: the model ended its answer inside its reasoning (5,641 tokens) and wrote no answer text. |
| Its build or tests failed | Its build or tests failed, 3 attempts in a row. |
| The check refused its change | The check refused its change, 3 attempts in a row. |
| A block could not be placed | CodeLead could not place its change in the files, 3 attempts in a row. |
| Nothing more is known | Its 3 attempts did not land. |

The gate's own last words are kept beside it, as `detail`, and the last attempt's record as `record`. The page folds them behind **Details**.

Two lines of advice follow, as `advice`:

- **Is a reopen likely to help now?** The last two attempts may have ended the same way, with the same model. Then the line says so, for example: `Trying again now will likely end the same way: the same model wrote an answer CodeLead could not read, twice`. It also says what would change that: a newer CodeLead, another model on the repair row, or a change to the plan. For a model that wrote no usable answer, the line is `Trying again on the same model will likely end the same way. The stronger model takes this part when one is set.`
- **Is anything lost by waiting?** `Nothing is lost by waiting: the part stays as it is. 3 parts that need it wait with it.` The count is of the parts whose need this part provides. It is left out when it cannot be counted.

The ask's **Reopen** button says what a reopen does, leaves and loses.

### Reopen a part

In the [Modernize wizard](../extension/modernize-wizard.md#5-rebuild), each part that waits on you has a button, such as **Reopen shell:menu**. It asks for your reason, then runs [`codelead modernize reopen`](../cli/codelead-modernize-reopen.md) in the old application's folder. It does what the chat's line below does, and you need no chat. While a run goes on, the run takes the part again at its next part.

Sometimes you want a part composed again, although it holds work already. For example, its request was composed from an older reading of the System Model, and the plan warns with `composed-older-reading`. Reopen the part, with your reason:

```console
/modernize --transform T9 --reopen sign-in:screen --reason "the model read again: ReturnUrl is a hidden field"
```

You can reopen the same part again with another reason. For example, it parked after your first reopen. The plan and the next composition then use your newest reason.

When other parts wait on a page, CodeLead keeps the walk's observations separate from your reason. For example, two steps might need different links on that page. The request to revise the page names both parts, the steps and the missing links, even if you edit the suggested reason.

<!-- described, not captured -->
```output
Rebuild (T9) reopen: sign-in:screen (screen): /account/sign-in
It is accepted (accepted by its walk (ev-<ID>)). Reason: the model read again: ReturnUrl is a hidden field
Evidence record (reopened): <YOUR_REBUILD>/.codelead/evidence/ev-<ID>.json
Nothing in the tree was changed: what sign-in:screen built stands as it is, and its next composition revises it in place. The parts that need it keep their states.
Part sign-in:screen: planned (planned again by a person (2026-11-24): the model read again: ReturnUrl is a hidden field; accepted before (ev-<ID>)). Next part: sign-in:screen (/account/sign-in). It is the same part: a person reopened it, and the next --next composes it again, revising in place what it built.
```

What happens then:

- You can reopen a part that holds work: accepted, landed and not accepted, landed and not walked, or satisfied. A part that is accepted on what regresses counts too.
- A parked part is reopened as before. Its attempts are counted again from zero.
- A planned part has nothing to reopen, and neither has a dropped part. CodeLead refuses both, says why, and writes nothing.
- The reopen writes one evidence record. It calls no model, and it changes nothing in the tree.
- The plan reads the part as planned again, until it lands again. `rebuild-plan.md` lists it under `Reopened by a person`.
- The next composition revises in place what the part built. Its request quotes your reason once, as a reason and not as an instruction.
- The parts that need it keep their states. Their need reads `met before, reopened since`, and nothing else is planned again.
- The check of accepted parts still protects what the part built, until its revision lands. Its own revision can change its own code and tests.
- The old landing is not judged again: `--judge-again` refuses it. The walk of the next landing judges the part anew.
- [`codelead rebuild run`](../cli/codelead-rebuild-run.md) takes the part like any planned part. The run summary lists it under `Reopened by a person`.

## Details

- **Folders**: the rebuild is `../<folder>-rebuild` by default, the `rebuildFolder` answer of the program. It is a git repository of its own, with CodeLead initialized in it. Its first commit is the scaffold, `CodeLead: the rebuild's scaffold from <template>`, unless you give `--no-commit`.
- **The ports**: the API and the web application never take a port that the old application answers on, nor each other's. A moved port is written into the API's launch settings and the web's dev script, or set as `ASPNETCORE_URLS` or `PORT` in the run profile.
- **The answers**: `--identity keep|drop`, `--database <CONNECTION_NAME>|sample-seed`, `--framework net10.0|net8.0`, `--template <NAME|PATH>`. A second `init` into a folder that it made says so and changes nothing.
- **The plan's files**: `docs/codelead/rebuild/rebuild-plan.json` and `rebuild-plan.md`, written by `rebuild init` and by `/modernize --rebuild-plan`.
- **The caps**: `run.unattended` in the manifest (`maxParts`, `maxCostUsd`, `maxMinutes`, `repairsPerSession`), or `--max-parts`, `--max-cost-usd` and `--max-minutes` for one run.
- **The ladder**: `run.models` in the manifest (`compose`, `repair`, `intervene`, `escalate`). With no `models` block, the ladder is off.
- **The run summary**: `.codelead/rebuild-run-<stamp>.md` and `.json`: each part, its outcome and its cost, and the accepted parts whose work no longer holds in the code. It also lists the parts that a person reopened. See [Rebuild run summary](../reference/rebuild-run-summary.md).
- **Planned again**: the plan's warning `contract-broken` names an accepted part whose work is gone from the code. The warning `contract-changed` names the identity seam when a cookie session across two origins needs a CORS policy that the seam's code lacks. A CORS policy is the API's rule for which origins may call it. The plan then revises the seam in place, once. When the revision landed and the code still lacks the policy, it is a person's turn. The same warning names the sign-in's endpoint when the API refused the walk's own account and its fake directory requires roles. The revision then makes roles optional, once.
- **What the check of accepted parts reads**: the plan, the evidence records and git, with no model call. It reads tests written in C# (xUnit, NUnit and MSTest) and in TypeScript or JavaScript (`it` and `test`). A changed test file in another language is a warning. The check never runs outside a rebuild.
- **The report**: `codelead rebuild-report` writes `.codelead/rebuild-report.html`, which the wizard shows.
- **Evidence**: `rebuild init` writes one record, `rebuild-init`. Each part's session writes its own.
- CodeLead uses a **local counter** in `.codelead/rebuild-order` to number [evidence records](../reference/evidence-record-format.md#the-fields-of-a-rebuild) and walk reports in the order it writes them. The plan can tell which of two numbered entries came later even if the clock went back. CodeLead keeps the counter out of commits.

## What it is not

- **A rebuild does not change the old code**. It reads the old application, and writes only in its own folder.
- **A rebuild is not finished when the run ends**. It is finished when [parity](walk-and-parity.md#parity-of-a-rebuild) says so, after a clean walk.
- **A parked part is not a failure of the run**. It is a part that needs a person, and the run says so.

## Related content

- [The eight stages](the-eight-stages.md#6-set-up-the-rebuild)
- [`codelead rebuild init`](../cli/codelead-rebuild-init.md), [`codelead rebuild`](../cli/codelead-rebuild.md) and [`codelead rebuild run`](../cli/codelead-rebuild-run.md)
- [`/modernize --rebuild-init`](../chat-commands/modernize.md#--rebuild-init) and [`--rebuild-plan`](../chat-commands/modernize.md#--rebuild-plan)
- [The System Model](system-model.md)
- [The walk and parity](walk-and-parity.md)
- [Unattended runs and the run lock](../concepts/unattended-runs.md)
- [Rebuild manifest](../reference/rebuild-manifest.md) and [Run profile](../reference/run-profile.md)
