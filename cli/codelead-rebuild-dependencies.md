---
title: codelead rebuild dependencies
description: See what each part of a rebuild's plan needs before it can be built, correct the list with a reason, and approve it.
kind: reference
area: cli
date: 2026-12-21
---

# codelead rebuild dependencies

**Applies to:** CodeLead 0.1 and later

`codelead rebuild dependencies` shows the dependencies of a rebuild's plan as one list: what each part needs before it can be built, and why. You can add a dependency, remove one, confirm one that only the model says, and approve the list. Each change needs a reason in your words. Run it in the rebuild repository that [`codelead rebuild init`](codelead-rebuild-init.md) made.

The plan follows your changes: a part is built after what it needs, as the list says. The build starts only on an approved list, when the rebuild requires it. See [What the build does with your changes](#what-the-build-does-with-your-changes) and [The approval where the build starts](#the-approval-where-the-build-starts).

## Name

`codelead rebuild dependencies` - Shows, changes and approves the dependencies of a rebuild's plan.

## Synopsis

```console
codelead rebuild dependencies [--part <PART>] [--depth <N>] [--dropped] [--json] [--target <REPO>]
codelead rebuild dependencies add <FROM> <TO> --reason <WORDS> [--kind <KIND>] [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies remove <FROM> <TO> --reason <WORDS> [--what <NEED>] [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies confirm <FROM> <TO> --reason <WORDS> [--what <NEED>] [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies withdraw <CHANGE> --reason <WORDS> [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies approve [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies unattended on|off [--target <REPO>]
codelead rebuild dependencies -h|--help
```

## Description

The [plan](codelead-rebuild.md#the-plan) cuts the rebuild into **parts**. A part is an endpoint of the new API, a screen of the new web application, or a prerequisite. A part often needs another part first. For example, a page calls an endpoint, so the endpoint is built first. Such a need is a **dependency**.

The plan works out the dependencies from the old application, with no model call. This command shows them as one list, so that you can check them. You can correct the list, and approve it. CodeLead's rule is that a person reviews and approves.

### What each dependency says

Each dependency has:

- the part that needs, and the part that it needs;
- a reason in plain words, such as `its page calls this endpoint`;
- who says so: `[proven]` when the old application's code shows it, `[model]` when the plan only infers it, `[you]` when a person added it. A dependency of the model that a person confirmed is `[model, confirmed by <NAME>]`;
- a kind, one of three:
  - `data`: a fact, or something that another part creates first;
  - `navigation`: a menu, a page, or a step of a [journey](../reference/journeys-format.md);
  - `structure`: an endpoint, a prerequisite, or the handler of a message.

A dependency is **open** when nothing in the plan gives it. For example, an account page needs the sign-in page, and no part of the plan builds the sign-in. The command says each open dependency, so that you see it before you approve.

### Without a subcommand: the list

The command computes the plan as `codelead rebuild --plan` does. It makes no model call and writes nothing. Then it prints three things:

1. One line of state: not approved yet, approved with nothing changed since, or changed since the approval and how. When the list is not approved, or changed, the next lines say what the build does about it. See [The approval where the build starts](#the-approval-where-the-build-starts).
2. **Look at these first**, when there is something to look at. It lists, in this order:
   - what changed since the approval;
   - changes that do not apply, and circles;
   - open dependencies;
   - the dependencies that the model infers, until a person confirms them;
   - proven dependencies that a person removed.
3. The tree.

### The tree

The parts that need nothing are at the top of the tree. Under each part are the parts that need it. Each part has one line with its title, its id and its state in the plan. The line under it starts with `because`. It says why the part needs the part above, and who says so.

A part that needs two parts shows under both. It is shown in full, with the parts that need it, under the last of the two in the plan's order. That is the part that lets it be built. Under the other part, it has one short line that says where it is shown.

- `--depth <N>` prints the first N levels only.
- `--part <PART>` prints one part: what it needs, and what needs it.
- `--dropped` shows the parts that the plan drops too. By default, they are left out.

### Change the list

Each change is one line in `docs/codelead/rebuild/dependencies.person.jsonl`, in the rebuild repository. A change has an id (`c1`, `c2`, and so on), who made it, when, and why. CodeLead never rewrites this file. It only adds lines. Commit it with the rest of the repository.

- `add <FROM> <TO>` says that the part `FROM` needs the part `TO`. The tree marks it `[you]`, with your name and your reason.
- `remove <FROM> <TO>` says that `FROM` does not need `TO`. You can remove a dependency that the evidence proves. It stays in the list, marked as removed, with your reason and what the evidence says.
- `confirm <FROM> <TO>` says that a dependency of the model is right. See [Confirm what the model says](#confirm-what-the-model-says).
- `withdraw <CHANGE>` takes back one of your changes: an add, a remove or a confirm.

Every change needs `--reason`. The default for `--by` is your git user name.

CodeLead refuses an add that closes a **circle**, where parts would each wait on another. The refusal names every part of the circle. When two parts share more than one dependency, `remove` lists them and changes nothing. Name one with `--what`.

When a line of the file cannot be read, the command says the line's number and reads the other lines. When the plan changes later, a change can stop applying. For example, an add now closes a circle, or a remove names a dependency that the plan no longer has. The command lists such a change under **Look at these first**.

### Confirm what the model says

Some dependencies come from the model, not from the old application's code. The tree marks them `[model]`, and **Look at these first** lists them. Check each one. When it is right, confirm it with your reason.

- `confirm <FROM> <TO>` adds one line to `dependencies.person.jsonl`, as every change does.
- The dependency stays as it was. It still applies, and the build does not change.
- An approval made before the confirm stays current, because the same dependencies apply.
- **Look at these first** no longer lists it. The tree marks it `[model, confirmed by <NAME>]`.
- `withdraw <CHANGE>` takes the confirmation back. Then the dependency asks for a look again.
- You can still remove a confirmed dependency. The remove wins, and the confirmation stays in the file.
- A plan can change after a confirm. The old application can prove the dependency later, or the plan can drop it. Then the confirmation is no longer needed. CodeLead does not apply it, and does not ask you to look at it.

You can confirm only a dependency that the model says. When two parts share more than one dependency, name one with `--what`, as with `remove`.

> [!NOTE]
> **For team leads:** a CodeLead made before `confirm` existed cannot read a confirm line. It says the line's number, and it reads every other change. The approval's hash is the same for both versions.

### What the build does with your changes

The plan reads your changes each time it is made, with no model call. The plan, the run and the list always agree on what applies.

- **An add** makes the part `FROM` wait for the part `TO`. `FROM` comes after `TO` in the plan's order. `FROM` is not built until `TO` is there, as for any other need. The plan's table shows the need as `person:<kind>`. For example, after `add sign-in:endpoint data-access`, the data access is built first, and the sign-in's endpoint waits for it:

  <!-- described, not captured -->
  ```output
    1. identity-seam (prerequisite; lane foundations): planned
    2. data-access (prerequisite; lane foundations): planned
    3. sign-in:endpoint (endpoint; lane foundations): planned
  ```

- **A remove** takes the need away: it no longer orders the two parts, and it no longer holds `FROM` back. The plan keeps the removed need in a place of its own. So the list still shows it, marked removed, with your reason and what the evidence says.
- **A prerequisite.** Every part comes after today's prerequisites, such as the caller-identity seam. That is the plan's own rule, not a need. When you remove a `prerequisite` need from one part, that part no longer waits for the prerequisite to be built. It stays after the prerequisite in the order, and every other part keeps its need. You can also add a need from a prerequisite to a later part. Then your add wins over the rule: the later part, and what it needs, come first.
- **A withdraw** takes your change back. The plan is then as it was before the change.
- **A change that does not apply** changes nothing. For example, an add would close a circle, or it names a part that the plan does not have. Or a remove names a dependency that the plan no longer has. The plan's warnings say it once, in the same words as the list.

With no file of changes, or an empty one, the plan is exactly as it was before.

### Approve the list

`approve` writes two files at the same moment:

- `docs/codelead/rebuild/dependencies.approval.json`: who approved, when, and a hash of the dependencies that apply;
- `docs/codelead/rebuild/dependencies.json`: the list as approved, with the plan's parts, for tools that read it.

The hash covers the two parts of each dependency, what the dependency is, and whether a person removed it. It does not cover the state of a part, a reason, a time or a confirmation. So the approval stays current while the parts are built. It changes when a dependency is added or removed. Then the first line says how many were added and removed since the approval.

Before it approves, the command says what is still open: open dependencies, and changes that do not apply. It approves all the same, because you have seen them. When nothing changed since the last approval, it writes nothing.

### The approval where the build starts

The rebuild's manifest says whether the build needs the approval: `run.dependencies.approval: "required"`. [`codelead rebuild init`](codelead-rebuild-init.md) writes it for every new rebuild. See [Run profile](../reference/run-profile.md#dependencies).

The approval is checked where paid work on the plan can start: the program's **Build and verify** stage, [`codelead rebuild run`](codelead-rebuild-run.md#the-dependency-lists-approval), and the chat's `/modernize --transform T9 --next` and `--intervene`. Work with no model call never waits for it, such as a part that the plan judges again by itself.

- **Approved, and unchanged since:** one line says so, and the work starts.
- **Not approved, or changed since, and a person is there:** one question. It says how many dependencies, between how many parts. When the list changed, it says only the difference: each added and removed dependency in one sentence, ten at most. It names what to look at first, five at most, and the command that shows the tree. The question has 12 lines at most. When there is more to say, the changes come first. A line then counts what is not shown, such as `And 4 more: codelead rebuild dependencies shows them all.` For example:

  <!-- described, not captured -->
  ```output
    31 dependencies between 21 parts.
    Look at these first:
    1. page /home/contact (home.contact:screen) needs the endpoint of home.contact: nothing in this plan gives it (GET /api/home/contact (home.contact:endpoint) is dropped).
    …
    The whole tree: codelead rebuild dependencies (in the rebuild's folder). To change the list first: codelead rebuild dependencies add, remove or withdraw, each with a reason.
  The rebuild's dependency list is not approved. Approve it (31 dependencies between 21 parts)? The build follows it: each part is built after what it needs.

  1. Approve the list
  2. Stop here: I change the list first
  ```

  **Approve the list** writes the two files, as `approve` does, in the name of the person at this machine, and the work starts. **Stop here** starts nothing and calls no model.
- **Nobody is there**, such as a run that nobody attends:
  - with the setting `approveUnattended` off (the default), the work does not start. It calls no model, and exits with 1. The words say why, and both ways out: approve the list, or turn the setting on.
  - with the setting on, the list is approved by itself. The approval says `mode: setting`. The run's notes and its summary say so in one sentence.

An approval names the list's hash. The plan can change later: a new reading of the old application, new journeys, or a change of yours. Then the approval reads **changed**, and the next start asks again, for the difference only.

### The setting for runs that nobody attends

`unattended on` lets a run that nobody attends approve the list by itself. `unattended off` turns it off again. The command writes `run.dependencies.approveUnattended` in the rebuild's manifest, and nothing else. On the program's page, the answer `rebuildApproveUnattended=on` does the same. See [`codelead modernize answer`](codelead-modernize-answer.md).

### A rebuild made before approvals

A rebuild made before approvals existed has no `run.dependencies.approval` in its manifest. Its build is never stopped or asked. Its plan, the dry run of its run, and this list each say once that the list is not approved, and how to approve it:

```output
The rebuild's dependency list is not approved.
This rebuild was set up before approvals existed, so its build neither waits nor asks for one.
To read the list: codelead rebuild dependencies.
To approve it: codelead rebuild dependencies approve.
```

The plan still follows your changes.

### When a change is refused

The command refuses a change, and writes nothing, when:

- there is no `--reason`;
- a part that you name is not in the plan (the words name the nearest ids);
- the add would close a circle, or the plan has that dependency already;
- the remove names a dependency that the plan does not have, or one that a person added (withdraw that change instead);
- the confirm names a dependency that the old application proves, or one that a person added or removed;
- the confirm names a dependency that a person confirmed already (the words name that change).

The words say why, and what to do. The exit code is 1.

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 1. See [Licence and plans](../concepts/licence-and-plans.md).

## Arguments

- **`<FROM>`**

  The part that needs, by its id, such as `orders.index:screen`. The tree prints each id in parentheses after the part's title.

- **`<TO>`**

  The part that `FROM` needs, by its id.

- **`<CHANGE>`**

  The id of a change, such as `c1`. `--json` lists the changes.

## Options

- **`--part <PART>`**

  Prints one part: what it needs, and what needs it. The default is the whole tree.

- **`--depth <N>`**

  Prints the first N levels of the tree. A cut part says how many parts need it. The default is every level.

- **`--dropped`**

  Shows the parts that the plan drops too.

- **`--json`**

  Prints the list, the approval's state and what to look at first, as one JSON object. Its fields are `edges`, `parts`, `changes`, `problems`, `circles`, `hash`, `approval`, `build` and `lookFirst`. `build` says whether the build needs the approval (`required` or `not asked`), and the setting `approveUnattended`. Each part also has its `feature` and that feature's `featureTitle` (when it has one), and its `area`: the lane the plan puts it in. A confirmed dependency has `confirmed`: the change, who, when and why.

- **`--target <REPO>`**

  The rebuild repository. The default is the current folder.

- **`--reason <WORDS>`**

  With `add`, `remove`, `confirm` and `withdraw`: why, in your words. It is required.

- **`--kind <KIND>`**

  With `add`: `data`, `navigation` or `structure`. The default is `data`.

- **`--what <NEED>`**

  With `remove` and `confirm`: which dependency, when the two parts share more than one. The refusal lists the values.

- **`--by <NAME>`**

  With `add`, `remove`, `confirm`, `withdraw` and `approve`: who makes the change. The default is your git user name.

## Examples

The examples come from CodeLead's tests. Their plan has 21 parts, in the shape of a rebuild of the Basic Store sample. The person is called Ana.

- See the list. Nothing is approved yet, so the state line says so. The rebuild requires the approval (`codelead rebuild init` made it), so the next lines say what the build does:

  ```console
  codelead rebuild dependencies
  ```

  ```output
  Not approved yet: 31 dependencies between 21 parts.
  The build does not start from it until it is approved: a person is asked where the build starts; a run nobody
    attends does not start (codelead rebuild dependencies unattended on lets it approve the list by itself).
  To approve it now: codelead rebuild dependencies approve.

  Look at these first:
    1. page /home/contact (home.contact:screen) needs the endpoint of home.contact: nothing in this
       plan gives it (GET /api/home/contact (home.contact:endpoint) is dropped).
    2. page /manage/index (manage.index:screen) needs the register page: nothing in this plan gives
       it.
    3. The model, not the evidence, says: GET /api/clients/details (clients.details:endpoint) needs
       page /clients/create (clients.create-post:screen): it works only after this page has run for
       the caller.

  The tree: under each part, the parts that need it.
  the caller-identity seam (identity-seam) - accepted
    POST /api/account/login (sign-in:endpoint) - accepted
      because it needs to know who is signed in [proven]
      sign-in form at /account/login (sign-in:screen) - accepted
        because its form posts to this endpoint [proven]
        page /manage/index (manage.index:screen) - shown under GET /api/manage/index
          because a visitor signs in on this page first [proven]
  …
  the data access (data-access) - accepted
    GET /api/home/index (home.index:endpoint) - accepted
      because it reads the database through this part [proven]
  …
    POST /api/clients/create (clients.create-post:endpoint) - planned
      because it reads the database through this part [proven]
      page /clients/create (clients.create-post:screen) - planned
        because its page calls this endpoint [proven]
        GET /api/clients/details (clients.details:endpoint) - planned
          because it works only after this page has run for the caller [model]
          page /clients/details (clients.details:screen) - planned
            because its page calls this endpoint [proven]
  …
  page /home/contact (home.contact:screen) - planned
    needs the endpoint of home.contact: nothing in this plan gives it (GET /api/home/contact is dropped)
  ```

  The page `/clients/details` needs two parts: its endpoint and the clients' list. It is shown in full under its endpoint, the last of the two in the plan's order. Under the clients' list, it has one line: `also needs GET /api/clients/details, shown there`.

- See one part, what it needs and what needs it:

  ```console
  codelead rebuild dependencies --part clients.details:screen
  ```

  ```output
  The part clients.details:screen:
  page /clients/details (clients.details:screen) - planned
    It needs:
      page /clients/index (clients.index:screen) - landed, not walked
        because it is opened from this page [proven]
      GET /api/clients/details (clients.details:endpoint) - planned
        because its page calls this endpoint [proven]
    What needs it:
      page /clients/edit (clients.edit:screen) - planned
        because step clients.edit-post-3 of its journey passes through this page [proven]
  ```

  The state line and **Look at these first** come before these lines, as in the first example.

- Add a dependency, with its kind and your reason:

  ```console
  codelead rebuild dependencies add orders.index:screen clients.index:screen --kind navigation --reason "each order links to its client"
  ```

  ```output
  Added (change c1): page /orders/index (orders.index:screen) needs page /clients/index (clients.index:screen).
  By Ana: each order links to its client.
  It is in docs/codelead/rebuild/dependencies.person.jsonl, and the tree marks it [you].
  The plan follows it from now on: the build orders and holds each part by the list as it applies.
  An approval made before reads changed until the list is approved again.
  ```

- Try an add that would close a circle. The page `/clients/edit` already needs the clients' list, which needs its endpoint. Nothing is written, and the exit code is 1:

  ```console
  codelead rebuild dependencies add clients.index:endpoint clients.edit:screen --reason "the list counts the edits"
  ```

  ```output
  Refused: GET /api/clients/index (clients.index:endpoint) cannot need page /clients/edit (clients.edit:screen).
  It would close a circle:
    GET /api/clients/index (clients.index:endpoint)
      would need page /clients/edit (clients.edit:screen) (your add)
    page /clients/edit (clients.edit:screen)
      needs page /clients/index (clients.index:screen): it is opened from this page
    page /clients/index (clients.index:screen)
      needs GET /api/clients/index (clients.index:endpoint): its page calls this endpoint
  Nothing was written.
  To go on, remove one of these dependencies first, then add this one again.
  The command to remove one: codelead rebuild dependencies remove <from> <to> --reason "<why>".
  ```

- Remove a dependency that the evidence proves. It stays in the list, marked as removed:

  ```console
  codelead rebuild dependencies remove clients.index:screen shell:menu --reason "the list opens from the home page only"
  ```

  ```output
  Removed (change c2): page /clients/index (clients.index:screen) needs the menu (shell:menu).
  By Ana: the list opens from the home page only.
  The evidence says: it is opened from this menu.
  It stays in the list, marked removed.
  The plan follows it from now on: the build orders and holds each part by the list as it applies.
  An approval made before reads changed until the list is approved again.
  ```

  In the tree, the page then shows the removal under its own line:

  ```output
      page /clients/index (clients.index:screen) - landed, not walked
        because its page calls this endpoint [proven]
        a dependency on the menu (shell:menu) was removed by Ana: the list opens from the home page only
          the evidence says: it is opened from this menu
  ```

- Take back a change:

  ```console
  codelead rebuild dependencies withdraw c1 --reason "the orders list does not link clients after all"
  ```

  ```output
  Withdrawn (change c3): change c1 no longer applies.
  It was Ana's add: page /orders/index (orders.index:screen) needs page /clients/index (clients.index:screen).
  By Ana: the orders list does not link clients after all.
  The plan follows it from now on: the build orders and holds each part by the list as it applies.
  An approval made before reads changed until the list is approved again.
  ```

- Confirm a dependency that only the model says. The model says that the details endpoint needs the create form first. Ana checked it:

  ```console
  codelead rebuild dependencies confirm clients.details:endpoint clients.create-post:screen --reason "the details page shows the client that the form made"
  ```

  ```output
  Confirmed (change c4): GET /api/clients/details (clients.details:endpoint) needs page /clients/create
    (clients.create-post:screen).
  By Ana: the details page shows the client that the form made.
  The model says: it works only after this page has run for the caller.
  It is in docs/codelead/rebuild/dependencies.person.jsonl, and the tree marks it [model, confirmed by Ana].
  It applies as before, and Look at these first no longer lists it.
  ```

  The tree then says who confirmed it. This is the end of `codelead rebuild dependencies --part clients.details:endpoint`:

  ```output
  The part clients.details:endpoint:
  GET /api/clients/details (clients.details:endpoint) - planned
    It needs:
      the data access (data-access) - accepted
        because it reads the database through this part [proven]
      page /clients/create (clients.create-post:screen) - planned
        because it works only after this page has run for the caller [model, confirmed by Ana]
    What needs it:
      page /clients/details (clients.details:screen) - planned
        because its page calls this endpoint [proven]
  …
  ```

- Try to confirm a dependency that the old application proves. Nothing is written, and the exit code is 1:

  ```console
  codelead rebuild dependencies confirm clients.details:screen clients.details:endpoint --reason "the page calls it"
  ```

  ```output
  Refused: the old application proves that page /clients/details (clients.details:screen) needs GET
    /api/clients/details (clients.details:endpoint): its page calls this endpoint.
  There is nothing to confirm: confirm is for a dependency that only the model says.
  Nothing was written.
  ```

- Take back the confirmation. The dependency still applies, and it asks for a look again:

  ```console
  codelead rebuild dependencies withdraw c4 --reason "the two pages are not linked after all"
  ```

  ```output
  Withdrawn (change c5): change c4 no longer applies.
  It was Ana's confirm: GET /api/clients/details (clients.details:endpoint) needs page /clients/create
    (clients.create-post:screen).
  By Ana: the two pages are not linked after all.
  The dependency applies as before, and Look at these first lists it again.
  ```

- Approve the list. What is still open is said first:

  ```console
  codelead rebuild dependencies approve
  ```

  ```output
  Approved with these 2 still open, as you have seen:
    - page /home/contact (home.contact:screen) needs the endpoint of home.contact: nothing in this
      plan gives it (GET /api/home/contact (home.contact:endpoint) is dropped).
    - page /manage/index (manage.index:screen) needs the register page: nothing in this plan gives it.
  Approved by Ana: 30 dependencies between 21 parts (hash 5ab2f0e65e49).
  Written: docs/codelead/rebuild/dependencies.approval.json and docs/codelead/rebuild/dependencies.json.
  The build starts from this list.
  A later change of the plan or of the list asks again, for the difference only.
  ```

- Let a run that nobody attends approve the list by itself:

  ```console
  codelead rebuild dependencies unattended on
  ```

  ```output
  A run nobody attends now approves the dependency list by itself when it is not approved, or changed since; its
    notes and its summary say so.
  ```

  The next line says where the setting was saved, and whether it was committed.

- See the list after one more add since the approval, with the top level of the tree only:

  ```console
  codelead rebuild dependencies --depth 1
  ```

  ```output
  Changed since the approval of 2026-12-18: 1 added, 0 removed.

  Look at these first:
    1. Added since the approval: page /orders/index (orders.index:screen) needs page /clients/index
       (clients.index:screen): Ana says: each order links to its client.
  …
  The tree: under each part, the parts that need it.
  the caller-identity seam (identity-seam) - accepted
    (6 more parts need it: a larger --depth shows them)

  the data access (data-access) - accepted
    (5 more parts need it: a larger --depth shows them)
  …
  ```

- Forget the reason. Nothing is written, and the exit code is 1:

  ```console
  codelead rebuild dependencies add orders.index:screen home.index:screen
  ```

  ```output
  Refused: a change needs a reason, in your words.
  Add --reason "<why>" and run it again.
  Nothing was written.
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The list was printed, or the change, the approval or the setting was written. An approval of a list that did not change since writes nothing, with 0. |
| `1` | The rebuild cannot be read, a part named is not in the plan, or a change or a setting was refused. Nothing was written. A folder without the Pro plan is refused too. |

## Files

| File | What the command does with it |
|---|---|
| `docs/codelead/rebuild/rebuild.json` | Reads the manifest, to compute the plan as `codelead rebuild --plan` does, and `run.dependencies`. `unattended` writes `run.dependencies.approveUnattended`, and nothing else. |
| `docs/codelead/rebuild/dependencies.person.jsonl` | Reads your changes. `add`, `remove`, `confirm` and `withdraw` each add one line. Nothing else writes it. |
| `docs/codelead/rebuild/dependencies.approval.json` | Reads the approval. `approve` writes it, and so does a start of the build that you approved, or that the setting approved. |
| `docs/codelead/rebuild/dependencies.json` | Written with the approval: the list as approved, for tools that read it. |

The plan reads `dependencies.person.jsonl` each time it is made. The approval does not change the plan: it lets the build start.

## See also

- [`codelead rebuild`](codelead-rebuild.md): `--plan` prints the plan's parts, lanes and critical path.
- [`codelead rebuild run`](codelead-rebuild-run.md): the run that builds the parts.
- [`codelead rebuild init`](codelead-rebuild-init.md): makes the rebuild and its plan.
- [The dependencies page](../extension/dependency-view.md): the same list as a page in VS Code.
- [The rebuild](../modernization/rebuild.md#the-plan-and-its-parts)
- [Evidence records](../concepts/evidence-records.md)
- [Glossary](../concepts/glossary.md)
