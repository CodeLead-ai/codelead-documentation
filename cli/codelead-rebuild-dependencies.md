---
title: codelead rebuild dependencies
description: See what each part of a rebuild's plan needs before it can be built, correct the list with a reason, and approve it.
kind: reference
area: cli
date: 2026-12-19
---

# codelead rebuild dependencies

**Applies to:** CodeLead 0.1 and later

`codelead rebuild dependencies` shows the dependencies of a rebuild's plan as one list: what each part needs before it can be built, and why. You can add a dependency, remove one, and approve the list. Each change needs a reason in your words. Run it in the rebuild repository that [`codelead rebuild init`](codelead-rebuild-init.md) made.

> [!IMPORTANT]
> In this version, the list is shown, changed and approved. The build does not follow your changes yet, and it does not ask for the approval yet. That comes in a later version. Today the plan is computed as before, whatever the list says.

## Name

`codelead rebuild dependencies` - Shows, changes and approves the dependencies of a rebuild's plan.

## Synopsis

```console
codelead rebuild dependencies [--part <PART>] [--depth <N>] [--dropped] [--json] [--target <REPO>]
codelead rebuild dependencies add <FROM> <TO> --reason <WORDS> [--kind <KIND>] [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies remove <FROM> <TO> --reason <WORDS> [--what <NEED>] [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies withdraw <CHANGE> --reason <WORDS> [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies approve [--by <NAME>] [--target <REPO>]
codelead rebuild dependencies -h|--help
```

## Description

The [plan](codelead-rebuild.md#the-plan) cuts the rebuild into **parts**. A part is an endpoint of the new API, a screen of the new web application, or a prerequisite. A part often needs another part first. For example, a page calls an endpoint, so the endpoint is built first. Such a need is a **dependency**.

The plan works out the dependencies from the old application, with no model call. This command shows them as one list, so that you can check them. You can correct the list, and approve it. CodeLead's rule is that a person reviews and approves.

### What each dependency says

Each dependency has:

- the part that needs, and the part that it needs;
- a reason in plain words, such as `its page calls this endpoint`;
- who says so: `[proven]` when the old application's code shows it, `[model]` when the plan only infers it, `[you]` when a person added it;
- a kind, one of three:
  - `data`: a fact, or something that another part creates first;
  - `navigation`: a menu, a page, or a step of a [journey](../reference/journeys-format.md);
  - `structure`: an endpoint, a prerequisite, or the handler of a message.

A dependency is **open** when nothing in the plan gives it. For example, an account page needs the sign-in page, and no part of the plan builds the sign-in. The command says each open dependency, so that you see it before you approve.

### Without a subcommand: the list

The command computes the plan as `codelead rebuild --plan` does. It makes no model call and writes nothing. Then it prints three things:

1. One line of state: not approved yet, approved with nothing changed since, or changed since the approval and how.
2. **Look at these first**, when there is something to look at. It lists, in this order:
   - what changed since the approval;
   - changes that do not apply, and circles;
   - open dependencies;
   - the dependencies that the model infers;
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
- `withdraw <CHANGE>` takes back one of your changes, an add or a remove.

Every change needs `--reason`. The default for `--by` is your git user name.

CodeLead refuses an add that closes a **circle**, where parts would each wait on another. The refusal names every part of the circle. When two parts share more than one dependency, `remove` lists them and changes nothing. Name one with `--what`.

When a line of the file cannot be read, the command says the line's number and reads the other lines. When the plan changes later, a change can stop applying. For example, an add now closes a circle, or a remove names a dependency that the plan no longer has. The command lists such a change under **Look at these first**.

### Approve the list

`approve` writes two files at the same moment:

- `docs/codelead/rebuild/dependencies.approval.json`: who approved, when, and a hash of the dependencies that apply;
- `docs/codelead/rebuild/dependencies.json`: the list as approved, with the plan's parts, for tools that read it.

The hash covers the two parts of each dependency, what the dependency is, and whether a person removed it. It does not cover the state of a part, a reason or a time. So the approval stays current while the parts are built. It changes when a dependency is added or removed. Then the first line says how many were added and removed since the approval.

Before it approves, the command says what is still open: open dependencies, and changes that do not apply. It approves all the same, because you have seen them. When nothing changed since the last approval, it writes nothing.

> [!NOTE]
> **For team leads:** a later version asks for this approval at the start of the build stage. A setting then approves by itself for runs that nobody attends.

### When a change is refused

The command refuses a change, and writes nothing, when:

- there is no `--reason`;
- a part that you name is not in the plan (the words name the nearest ids);
- the add would close a circle, or the plan has that dependency already;
- the remove names a dependency that the plan does not have, or one that a person added (withdraw that change instead).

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

  Prints the list, the approval's state and what to look at first, as one JSON object. Its fields are `edges`, `parts`, `changes`, `problems`, `circles`, `hash`, `approval` and `lookFirst`.

- **`--target <REPO>`**

  The rebuild repository. The default is the current folder.

- **`--reason <WORDS>`**

  With `add`, `remove` and `withdraw`: why, in your words. It is required.

- **`--kind <KIND>`**

  With `add`: `data`, `navigation` or `structure`. The default is `data`.

- **`--what <NEED>`**

  With `remove`: which dependency, when the two parts share more than one. The refusal lists the values.

- **`--by <NAME>`**

  With `add`, `remove`, `withdraw` and `approve`: who makes the change. The default is your git user name.

## Examples

The examples come from CodeLead's tests. Their plan has 21 parts, in the shape of a rebuild of the Basic Store sample. The person is called Ana.

- See the list. Nothing is approved yet, so the state line says so:

  ```console
  codelead rebuild dependencies
  ```

  ```output
  Not approved yet: 31 dependencies between 21 parts.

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
  The build does not follow the list's changes yet, nor ask for its approval: that comes next.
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
  The build does not follow the list's changes yet, nor ask for its approval: that comes next.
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
  The build does not follow the list's changes yet, nor ask for its approval: that comes next.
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
  The build does not follow the list's changes yet, nor ask for its approval: that comes next.
  ```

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
| `0` | The list was printed, or the change or the approval was written. An approval of a list that did not change since writes nothing, with 0. |
| `1` | The rebuild cannot be read, a part named is not in the plan, or a change was refused. Nothing was written. A folder without the Pro plan is refused too. |

## Files

| File | What the command does with it |
|---|---|
| `docs/codelead/rebuild/rebuild.json` | Reads the manifest, to compute the plan as `codelead rebuild --plan` does. |
| `docs/codelead/rebuild/dependencies.person.jsonl` | Reads your changes. `add`, `remove` and `withdraw` each add one line. Nothing else writes it. |
| `docs/codelead/rebuild/dependencies.approval.json` | Reads the approval. `approve` writes it. |
| `docs/codelead/rebuild/dependencies.json` | `approve` writes it: the list as approved, for tools that read it. |

The plan reads none of these files in this version.

## See also

- [`codelead rebuild`](codelead-rebuild.md): `--plan` prints the plan's parts, lanes and critical path.
- [`codelead rebuild run`](codelead-rebuild-run.md): the run that builds the parts.
- [`codelead rebuild init`](codelead-rebuild-init.md): makes the rebuild and its plan.
- [The rebuild](../modernization/rebuild.md#the-plan-and-its-parts)
- [Evidence records](../concepts/evidence-records.md)
- [Glossary](../concepts/glossary.md)
