---
title: codelead rebuild journeys
description: Compare the rebuild's copy of the journeys with the System Model's draft, and refresh the copy's drafted journeys from the draft.
kind: reference
area: cli
date: 2026-11-25
---

# codelead rebuild journeys

**Applies to:** CodeLead 0.1 and later

`codelead rebuild journeys` compares the rebuild's copy of the journeys with the System Model's draft in the old application. With `--refresh`, it replaces the copy's drafted journeys with the draft's, and keeps what a person made. Run it in the rebuild repository that [`codelead rebuild init`](codelead-rebuild-init.md) made.

## Name

`codelead rebuild journeys` - Compares the rebuild's copy of the journeys with the System Model's draft, and refreshes it.

## Synopsis

```console
codelead rebuild journeys [--target <REPO>] [--refresh [--include-recordings]]
codelead rebuild journeys --keep-expectation <STEP> [--export <FILE>] [--target <REPO>]
codelead rebuild journeys --prove [--base <URL>] [--target <REPO>]
codelead rebuild journeys -h|--help
```

## Description

A **journey** is a path that a person takes through the application, step by step, with what each step must show. [The walk](../modernization/walk-and-parity.md) follows the journeys to judge each part of the rebuild. See [Journeys format](../reference/journeys-format.md).

The rebuild walks its own copy of the journeys, `docs/codelead/rebuild/journeys.json`. `codelead rebuild init` makes this copy once. It merges three sources: the System Model's draft, the Analyst's recordings and the Explorer's stories. See [The journeys, from three sources](../modernization/rebuild.md#the-journeys-from-three-sources).

The draft is `docs/codelead/rebuild/journeys.draft.json` in the old application. [`codelead model`](codelead-model.md) writes it again each time it runs. A newer CodeLead can draft the journeys otherwise, for example with a sign-in that the earlier draft did not have. The copy does not change by itself. No stage of the program copies the journeys again, and a second `rebuild init` changes nothing.

> [!NOTE]
> **New to this?** The copy belongs to the rebuild repository, and you commit it there. CodeLead never writes over it without this command. So a journey that you recorded or wrote by hand is safe.

### Without --refresh: how the copy stands

The command reads the copy and the draft, and prints one line. It writes nothing. The line says one of two things:

- the copy stands as the draft writes it;
- the copy stands otherwise than the draft, and how.

The comparison reads the copy's drafted journeys, the journeys whose `source.kind` is `model`, against the draft. A drafted journey that a person marked, with a `note` or a `covers` list on a step, is not compared. It says:

- the drafted journeys that the draft now writes otherwise. CodeLead compares what each step does and expects, its user and its title. A step's `note` and `covers` are left out;
- the drafted journeys that the draft no longer writes;
- the draft's journeys that the copy does not hold;
- whether the draft signs its users in another way than the copy, such as `given/explicit` against `registered`.

Each user's account is left out of the comparison too: in `users`, and wherever a step quotes it, such as in a title. The account is yours. A test account in place of the draft's placeholder is no difference.

The exit code is 0 in both cases. Read the words, not the exit code.

When the copy signs in as accounts that the walk is given, the lines of [the walk's passwords](#the-walks-passwords) follow, as after a refresh.

### With --refresh: what is kept and what is replaced

`--refresh` writes the copy anew from the draft as it is now. It **keeps**, as they stand:

- every journey that did not come from the draft: the Analyst's recordings, the Explorer's stories, and the journeys written by hand (with no `source`);
- a drafted journey that a person marked: one with a step that has a `note` or a `covers` list.

It **replaces** every other drafted journey with the draft's journey of the same id. It **adds** the draft's journeys that the copy does not hold. It **removes** the drafted journeys that the draft no longer writes. The users and the identity of the kept journeys stay. The draft's users and identity come with the draft's journeys.

What you wrote in a user that the copy holds too is kept, such as a test account in place of the placeholder. The command says so on a line such as `Kept: the account of user user.` The draft's steps that quote the placeholder then quote your account. A placeholder that the draft wrote is not kept as yours.

The command then prints what it did: the journeys replaced, added, removed and kept, each by id. When the draft's journey is the same as a kept journey, CodeLead keeps the kept one. A draft's journey that the walk's check refuses in the new file is left out, on a `Left out:` line with the reason.

> [!IMPORTANT]
> A refresh can replace an unsaved edit to a drafted journey unless a step has a `note` or a `covers` list. A conflict with a saved correction stops the refresh even without a note. [Resolve the conflict](../reference/journey-corrections.md#resolve-a-conflict) before retrying. Check `git diff` after refreshing.

### When the refresh writes nothing

`--refresh` refuses, and leaves the copy as it was, when:

- **The merge would remove a journey kept in this copy.** Compare the kept journey with the incoming draft for duplicate routes and expectations. Check the users they reference and resolve the conflict before refreshing again.
- the draft signs its users in another way than a kept journey does. One journeys file signs its users in one way only;
- the merged journeys are not a file that the walk takes;
- the old application's draft is missing or unreadable
- the corrections file is unreadable, unsupported, ambiguous or contains a private value
- a corrected journey fails validation or the local journey conflicts with the correction.

With `--include-recordings`, a missing old application folder stops the import. A recording already imported keeps its local copy even if you draft the recording again. If a recording uses another sign-in method, record again using the choice the command names. Other compatible recordings can still be imported. Check the final counts and the reasons for omitted recordings.

The words say why. A refused refresh has the exit code 1.

### The walk's passwords

When the journeys sign in as accounts that the walk is given, the command ends with what you must do before a walk. It prints one line for each user:

- the variable that holds the user's password for the walk, such as `CODELEAD_WALK_PASSWORD_USER`, and whether it is `set` or `not set`;
- when a file of passwords is named, whether it holds a password for the account. The file is the one that `CODELEAD_WALK_CREDENTIALS` names, else `run.unattended.credentials` of the run profile.

The lines never show a password or the file's path. Journeys that register their users print none of these lines.

When an account is still the draft's placeholder, such as `walk-user-1@example.com`, one more line says so. A walk of the old application needs a real test account there. A walk of the rebuild can keep the placeholder when the rebuilt API holds a fake directory for Development. The walk gives its accounts to that directory. The line says whether the API's code holds one.

### After the refresh

1. Read the changes: `git diff docs/codelead/rebuild/journeys.json`.
2. Read the command's last lines, and do what they say. Set each password variable that is `not set`, or name a file of passwords outside the repository in `run.unattended.credentials`. See [Passwords](../analyst/passwords.md).
3. For a walk of the old application, write a real test account in place of each placeholder. The next refresh keeps it.
4. Commit the file before the next run.

The plan reads the new copy at its next turn. A part that a walk accepted stays accepted while that walk judged its own steps as the new copy writes them. When its own steps changed, the run judges it again by itself, with no model call. When they fail, the plan plans it again, to be revised in place. See [When a part's steps change](../modernization/rebuild.md#when-a-parts-steps-change).

A newer draft can give a step an action that an earlier draft could not name. For example, the earlier draft wrote `orders.cancel-4` with no action, `Act on the link written as "#" + order.Id`. The newer draft clicks the first link to `/Orders/Details`. Run [`codelead model`](codelead-model.md) in the old application first, so that the draft is the newer one, then refresh. Until then, the plan judges no part on such a step. See [Steps a person completes](../reference/journeys-format.md#steps-a-person-completes).

Without a password for each account, [`codelead rebuild run`](codelead-rebuild-run.md) refuses at its checks, with the line `The walk's passwords: …`.

### With --prove: the journeys walked on the old application

The draft writes each step's expectation from the System Model. A wrong one makes the run repair a screen that is right. So `--prove` walks the copy on the old application, with the same walk, its old addresses as written. An unchanged draft can fail because it expects the wrong result. A saved correction or an imported recording can also be wrong. For a correction, [replace or drop it](../reference/journey-corrections.md#resolve-a-conflict) before refreshing. For an imported journey, check the expectation in the rebuild’s copy. Run `codelead rebuild journeys --prove` in the rebuild after correcting either one.

Here is an example of a draft defect.

<!-- described, not captured -->
```output
A defect of the draft: clients.edit-post-5 fails on the old application (on /Clients/Details/1, expected ^/Clients/Edit$ (clicked "Save")). No part is judged on it: `codelead model` and then `codelead rebuild journeys --refresh` draft it anew, or a person corrects the step in the journeys; `codelead rebuild journeys --prove` walks them on the old application again.
```

The results go in `docs/codelead/rebuild/journeys-proof.json`, beside the journeys, never in them. Each step's result is kept with the hash of the step. A note you add changes no hash, so the mark stays. A step that `--refresh` drafts anew has a new hash, so the proof no longer speaks for it. Prove the journeys again after a refresh.

The plan reads the proof. It leaves a defect of the draft out of every part's own steps, and warns with `draft-defect`. A step that is only blocked on the old application stays a part's step.

Some steps send a form whose answer the old code cannot tell. For such a step, the proof also notes what the old application did. Its page stayed on the form, or it went on to another page. It keeps only that word, never what the page showed or what was typed. The walk of the rebuild then holds the rebuilt page to the old answer. See [A form that the old action can refuse](../modernization/walk-and-parity.md#the-walk-of-a-rebuilds-part). A proof written before this note still reads, without it. To add the note to an existing rebuild, run `--prove` again. You do not need `codelead model` or `--refresh`, because the steps do not change.

#### What the proof keeps besides pass and fail

A step that does not pass on the old application is not always a defect of the draft. The proof records these other answers on each step in `journeys-proof.json`.

- **Not proven after a request that can write.** Without a reset, the proof tries independent reads first and keeps prerequisites in order. If an earlier journey sent a request that can write, a later failure or blocked step gets `notProven` set to `after-write`. It waits for proof on clean data. The plan and the walk leave it out of judgement. Restore the copy and [set or approve a reset before each journey](../modernization/source-run-profile.md#restore-a-disposable-copy-before-each-journey) before proving it again.

- **Not proven, because the proof walked signed out.** Some journeys need a signed-in user. CodeLead finds them with the rule that gives the rebuild's walk its own accounts. A step of the journey expects a page that the old application shows only to a signed-in person. The journey itself does not sign in. With your Yes, the proof [registers a throw-away account](#when-a-journey-needs-a-signed-in-user) and walks the journey signed in. Without it, the journey is walked signed out. Its steps that do not pass then get `"notProven": "signed-out"`. The proof notes nothing else of such a journey. No part is judged on the steps that fail there.
- **A control that the old page disables.** The step's last action clicks a control, and the old page shows that control disabled. For example, the Basic Store sample disables **Delete client** for a client that has orders. The step gets `"observed": "disabled"`. The walk of the rebuild then looks at the rebuilt control, and never clicks it. The step passes when the rebuilt control is disabled too. It fails when the control can be clicked, or is not there.
- **A form that the old page stops.** This answer is only for a form step that expects the request alone. The draft could not tell the old answer of such a form. The old page's own script stops the untouched form. Nothing is sent, and the page stays. The step gets `"observed": "not-sent"`. The rebuilt page passes when it also sends nothing and stays. It fails when it sends the form.

The two answers of the old page are no defect of the draft. A part is judged on such a step, by the old answer. After such a step, the old application goes no further in the journey. So no part is judged on the steps after it, and the walk of the rebuild does not walk them. It says `not walked: it waits on …`.

The first lines then say each kind apart. For example, on the Basic Store sample's proof of 2026-12-19:

<!-- described, not captured -->
```output
Walked docs/codelead/rebuild/journeys.json on the old application at http://localhost:5080/: 96 steps pass, 2 answered by the page (2 disabled, 0 not sent), 12 not proven (signed out), 7 fail, 6 blocked. Written: docs/codelead/rebuild/journeys-proof.json.
…
Answered by the old page: clients.delete-confirmed-5 finds "Delete client" disabled there. The rebuilt page is judged by that answer: its control must be disabled too, and the walk clicks nothing.
Not proven on the old application: the proof walked signed out, and these journeys need a signed-in user: manage.change-password-post (manage.change-password-post-3, manage.change-password-post-4, manage.change-password-post-5); … No part is judged on the 4 steps that fail there. The way out: restore the copy of the old application's data and run `codelead rebuild journeys --prove` in a terminal. It asks to register a throw-away account there, and says why when it cannot. Otherwise a person checks these steps.
```

#### When a journey needs a signed-in user

Some pages of the old application answer only a signed-in user. For example, the Basic Store sample shows its account page, `/Manage`, only after you sign in. CodeLead can register a throw-away account on the old application, sign in with it, and walk such a journey as that user. It asks you first, at each proof, after the question about the reset:

> 4 journeys need a signed-in user. Register throw-away accounts, one for each signed-in user of each journey (4 at least), through the Register page of http://localhost:5080? Say Yes only for a copy that you can lose: without a reset the accounts stay in its data, named walk...@example.invalid. The password is never shown or saved. With No, the steps that need the session stay not proven.

Say Yes only when the data is a copy that you can lose. CodeLead does not keep your answer. An unattended run registers nothing.

CodeLead uses only the application's own Register page and sign-in page. It never reads or changes the tables of users in the database. Each journey gets an account of its own for each user who must be signed in, registered after that journey's reset. A journey that is walked again registers again. Without a reset, these journeys go last, and the accounts stay in the data. CodeLead does not delete them. Restore the copy to take them out.

CodeLead then checks that the account is signed in. It asks for a protected page as a visitor, and the application must refuse. It asks again with the account, and the page must answer. The lines of the proof say it:

<!-- described, not captured -->
```output
Registering a throw-away account on the old application for manage.change-password-post, named walk...@example.invalid.
…
Signed in with an account registered for this proof: manage.change-password-post, manage.link-login, manage.remove-login, manage.set-password-post. GET /Manage/Index refuses a visitor and answers the account.
```

A signed-in journey can still stop at a step. For example, the sample shows the **Create** link for a password only to a user who has none. The throw-away account has one, so that step fails.

CodeLead tries once. When the first account does not work, it registers no other one in that proof. The journeys are then walked signed out, and one line says why:

<!-- described, not captured -->
```output
No session on the old application for manage.change-password-post: the old application answered the register form with the form again (HTTP 200). Its rules may refuse the password, or ask for more. CodeLead tried once and did not try again.
```

CodeLead does not ask, and registers nothing, in these cases:

- The proof does not run at the exact local address of the old application's [run profile](../modernization/source-run-profile.md).
- The System Model does not show one register form and one sign-in form with an account field and password fields only.
- No protected page can be asked for by its address.
- The environment variable `PWDEBUG` is set, or `DEBUG` holds `pw` or a `*`, or `DEBUG_FILE` is set with `DEBUG`. The browser could then print what is typed.

The password is made in memory and is never written. When CodeLead started the old application, it also checks the output file it keeps of it, `.codelead/acceptance/servers/source.log`, after the application stops. If the application printed the password there, CodeLead removes it and says so. When the application could not be stopped, it can print there again. One line then tells you to look at that file. CodeLead does not check the application's other logs. If you stop CodeLead by force, that check does not run.

The proof file keeps how each of these journeys was walked, and never the account's name:

```json
{
  "sessions": {
    "manage.change-password-post": { "session": "registered", "checked": "GET /Manage/Index", "account": true },
    "manage.set-password-post": { "session": "none", "why": "not-tried" }
  }
}
```

`account` says that an account can be in the old application's data. It is there whenever the register form was sent, unless the application only showed the form again. `why` is a fixed word, such as `declined`, `form-again` or `no-session`.

#### Older proofs

A proof written before these answers reads as before: every step that fails there is a defect of the draft. Run `--prove` again to record the answers. An older CodeLead reads a new proof as before too, so it judges no part on these steps.

**What the exit code says.** The command writes the proof even when a step fails on the old application. Exit code 1 calls for a review of the failing expectation. Check whether it came from the draft, a saved correction or a recording before changing it and proving the journeys again. The exit code 1 does not mean that the proof is missing, and it stops nothing. The plan and the run read the proof all the same, and judge no part on that step. The exit code is 0 when no step is a defect of the draft. Each other step then passes, is answered by the old page, is not proven, or is only blocked. A proof with steps not proven or blocked is not complete, and its last line says what is left:

<!-- described, not captured -->
```output
No step fails for the draft's own reason, and the proof is not complete: 12 steps not proven (signed out).
```

When nothing could be walked, for example because nothing answers at the address, the command writes no proof, and the exit code is 1 too. Its words then start with `The journeys … were not walked on the old application`.

A request that can write is a POST, PUT, PATCH or DELETE sent to the application's own machine, on any port, over HTTP or HTTPS. It counts when it is sent, even when no answer comes back. A request to an action that the System Model identifies as writing data counts too. The handshake of a live connection, at an address that ends in `/negotiate`, does not count. A request that the System Model shows to only read data does not count either. An unknown GET or incomplete traffic alone leaves later failures open to judgement. The page's own answers, such as a disabled control or a form it stopped, still count.

The proof prints the counts of the earlier proof and of this walk. Then it compares the two step by step. It looks only at steps that you have not changed since. A step counts when it passed before, or the old page answered it, and its answer is different now. A step that passes now does not count, except when the old page's answer to its form changed. The rebuild is held to that answer. For example, a registration went on before, and now the old page shows its form again because the name is taken. When a step counts, CodeLead asks before it replaces the file. It names at most ten steps, fewer when the names are long. For example, **Delete client** passed before, and now the old page disables it. So CodeLead asks, even when another step passes for the first time.

The question names both addresses when the earlier proof was recorded at another one. It also says when the earlier proof ran without resets and this walk ran with them. A step that you dropped or changed never counts, so a proof after `--refresh` is written with no question for it.

Choose Yes if the old application itself changed. Choose No to keep the earlier proof. An unattended run keeps it by itself. When the earlier proof is kept, the exit code is 1, because nothing was written. The command then prints this walk's failed, blocked and unproven steps, marked `This walk, not saved`. To choose again, run `codelead rebuild journeys --prove` in a terminal. A saved proof that cannot be read is replaced, and one line says so.

The field `isolation` in the file says whether a reset ran before each journey (`reset`) or not (`none`). Without resets, a pass can also depend on data that an earlier journey left. One line says so when a walk without resets follows a proof that had them. An older file has no such field.

The walk sends the journeys' forms. Use a disposable copy. An optional reset runs before each journey only with your approval for this proof. Without it, restore the copy yourself before the proof. If the reset fails, the proof stops, says why, and any previous proof file stays unchanged. With a [run profile](../modernization/source-run-profile.md) of the old application, CodeLead starts it for the walk when nothing answers at its address. It stops it after. An application that already answered is never stopped. With no profile, start the application yourself and pass `--base`. Whatever answers is walked as it is, also an error page. One line says what answered. When nothing answers and CodeLead may not start it, nothing is walked. The words then say the way out, and the exit code is 1.

### Where the difference is said

The plan says the same as this command, without `--refresh`. It warns with `journeys-draft-moved` when the copy stands otherwise than the draft. The same words are one of the plan's notes. The start of `codelead rebuild run`, its dry run and `codelead rebuild init` print the plan's notes.

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 1. A rebuild counts as on the Pro plan when its own folder has the plan, or the old application that its manifest names has it. See [Licence and plans](../concepts/licence-and-plans.md).

## Options

- **`--target <REPO>`**

  The rebuild repository. The default is the current folder.

- **`--refresh`**

  Updates the copy from the draft and [saved corrections](../reference/journey-corrections.md). The command reports which corrections applied and why it left others out. Resolve conflicting local edits before refreshing.

- **`--include-recordings`**

  Use with `--refresh` to import only new confirmed Analyst recordings into an existing rebuild. Existing journeys and users stay as written. CodeLead skips sources already imported, reports duplicates and refuses a draft that fails the walk's check. The final line counts journeys and recordings separately. An undrafted recording counts as one recording left out and supplies no journeys. A recording with at least one journey imported counts once. If the sign-in differs, record again and choose the option used by the rebuild (New users, Given accounts or Integrated). To refresh model journeys too, run `--refresh` separately. From the rebuild, run `--prove` against a resettable copy of the old application. Only imported steps that pass with their current definition can judge the rebuild. Older CodeLead versions refuse the `proofRequired` field in the updated copy.

- **`--keep-expectation <STEP>`**

  Preview an edited model step's expectation and its destination, then type `yes` in the terminal to save it beside the old application's draft. Use the step ID in the rebuild. Run `--refresh` and then `--prove` to use the saved correction here.

- **`--export <FILE>`**

  With `--keep-expectation`, write the confirmed corrections to a new file. Copy it beside the original draft as `journeys.corrections.json` when you have write access.

- **`--prove`**

  Walks the copy on the old application and writes `docs/codelead/rebuild/journeys-proof.json`. Each step that fails there for the draft's own reason is said as a defect of the draft. The old page's own answers and the steps not proven are said apart.

- **`--base <URL>`**

  With `--prove`: the old application's address. The default is the address of its run profile.

## Examples

The examples come from CodeLead's tests. In them, the rebuild was made before the draft signed its users in, and the old application is in `../old`.

- See how the copy stands against the draft. Here one drafted journey is drafted otherwise now, and the draft signs its users in another way:

  ```console
  codelead rebuild journeys
  ```

  <!-- described, not captured -->
  ```output
  The journeys copy docs/codelead/rebuild/journeys.json stands otherwise than the System Model's draft ../old/docs/codelead/rebuild/journeys.draft.json: 1 drafted journey is drafted otherwise now (orders.edit-post); the draft signs its users in as given/explicit, the copy as registered. The copy is the rebuild's own and is not rewritten by itself: `codelead rebuild journeys --refresh` replaces its drafted journeys with the draft's, and keeps the Analyst's, the Explorer's, those written by hand and a drafted journey a person marked with a note or a covers; after it, a part a walk accepted whose own steps changed is judged again by the run itself, and planned again when they fail.
  ```

  Nothing is written, and the exit code is 0.

- Refresh the copy from the draft:

  ```console
  codelead rebuild journeys --refresh
  ```

  <!-- described, not captured -->
  ```output
  Written: docs/codelead/rebuild/journeys.json, from the System Model's draft ../old/docs/codelead/rebuild/journeys.draft.json.
  Replaced with the draft's: orders.edit-post.
  Added from the draft: none.
  Removed (drafted no more): none.
  Kept as they were: none.
  The file is the repository's: git diff shows what changed; commit it before the next run. The plan reads it at its next turn. A part a walk accepted stays accepted while that walk judged its own steps as the journeys write them now. Where they changed, the run judges it again by itself, with no model call, and plans it again, to be revised in place, when they fail.
  The walk signs in as the accounts the journeys give, each with its password, which is never written in the journeys:
  - user (walk-user-1@example.com): CODELEAD_WALK_PASSWORD_USER is not set, and no file of passwords is named (CODELEAD_WALK_CREDENTIALS, or run.unattended.credentials of the run profile).
  The account of user, walk-user-1@example.com, is the draft's placeholder. A walk of the old application needs a real test account there: write it in users.user.account of docs/codelead/rebuild/journeys.json. A walk of this rebuild can keep it when the rebuilt API holds a fake directory for Development, which the walk gives its accounts to: none is in the API's code yet (the sign-in's endpoint builds it).
  ```

  The copy now signs its users in as the draft does: `identity` is `{ "mode": "given", "credentials": "explicit" }`, and the one user is `user`, with the placeholder account `walk-user-1@example.com`. The journey's second step types `{user.account}` and `{user.password}`, then clicks **Sign in**.

- Run it again after the refresh. The copy stands as the draft writes it, and the plan's warning is gone:

  ```console
  codelead rebuild journeys
  ```

  <!-- described, not captured -->
  ```output
  The journeys copy docs/codelead/rebuild/journeys.json stands as the System Model's draft ../old/docs/codelead/rebuild/journeys.draft.json writes it.
  The walk signs in as the accounts the journeys give, each with its password, which is never written in the journeys:
  - user (walk-user-1@example.com): CODELEAD_WALK_PASSWORD_USER is not set, and no file of passwords is named (CODELEAD_WALK_CREDENTIALS, or run.unattended.credentials of the run profile).
  The account of user, walk-user-1@example.com, is the draft's placeholder. A walk of the old application needs a real test account there: write it in users.user.account of docs/codelead/rebuild/journeys.json. A walk of this rebuild can keep it when the rebuilt API holds a fake directory for Development, which the walk gives its accounts to: none is in the API's code yet (the sign-in's endpoint builds it).
  ```

- Refresh a copy where you wrote a test account in place of the placeholder. The refresh keeps the account, and says so:

  ```console
  codelead rebuild journeys --refresh
  ```

  <!-- described, not captured -->
  ```output
  Written: docs/codelead/rebuild/journeys.json, from the System Model's draft ../old/docs/codelead/rebuild/journeys.draft.json.
  Replaced with the draft's: orders.edit-post.
  Added from the draft: none.
  Removed (drafted no more): none.
  Kept as they were: none.
  Kept: the account of user user.
  The file is the repository's: git diff shows what changed; commit it before the next run. The plan reads it at its next turn. A part a walk accepted stays accepted while that walk judged its own steps as the journeys write them now. Where they changed, the run judges it again by itself, with no model call, and plans it again, to be revised in place, when they fail.
  The walk signs in as the accounts the journeys give, each with its password, which is never written in the journeys:
  - user (desk-tester@example.org): CODELEAD_WALK_PASSWORD_USER is set.
  ```

  The account is a test account now, so no line names a placeholder. The password is never shown.

- Refresh a copy where a person wrote a `note` on a step of the drafted journey. The journey is kept, so its users sign in as before, and the draft signs them in another way. Nothing is written, and the exit code is 1:

  ```console
  codelead rebuild journeys --refresh
  ```

  <!-- described, not captured -->
  ```output
  Refused: the draft signs its users in as given/explicit, and the journeys kept (orders.edit-post) as registered: one spec signs its users in one way, so nothing was replaced. docs/codelead/rebuild/journeys.json is as it was.
  ```

  To go on, remove the `note`, so that the draft replaces the journey, and refresh again. A journey that you keep must sign in as the draft does: change the copy's `identity` and the journey's user first.

- Run it in a folder that is not on the Pro plan. The exit code is 1:

  ```console
  codelead rebuild journeys
  ```

  ```output
  The modernization program is in CodeLead's Pro plan; this folder's licence is missing. Ask for a licence that includes it.
  ```

A journey that the refresh keeps is listed with its reason, in the form `Kept as they were: <JOURNEY_ID> (from the Analyst's recordings)`. The other reasons are `from the Explorer's stories`, `written by hand`, and `a drafted journey a person marked (a step's note or covers)`.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The copy was compared with the draft, whether it stands as the draft or otherwise. With `--refresh`: the copy was written. With `--prove`: the proof was written, and no step is a defect of the draft. Each other step passes on the old application, is answered by the old page, is not proven, or is only blocked there. |
| `1` | No rebuild manifest, a copy that cannot be read, or a draft that is missing or cannot be read. With `--refresh`: the refresh was refused, and nothing was written. With `--prove`: the proof was written, and a draft, corrected or imported expectation failed on the old application, or nothing was written, because nothing could be walked, the proof stopped, or the earlier proof was kept. A folder without the Pro plan is refused too. |

## Files

| File | What the command does with it |
|---|---|
| `docs/codelead/rebuild/rebuild.json` | Reads the manifest: the old application's folder (`source.repository`), and the copy's file when `run.journeys` names another one. |
| `docs/codelead/rebuild/journeys.json` | Reads the copy. `--refresh` writes it. |
| `docs/codelead/rebuild/journeys.draft.json` in the old application | Reads the draft. Never writes it. |
| `docs/codelead/rebuild/journeys-proof.json` | `--prove` writes it: each step's result on the old application, by the step's hash. A step can also carry `observed` (`stayed`, `went-on`, `disabled` or `not-sent`) and `notProven` (`signed-out` or `after-write`). The file's `isolation` says whether resets ran (`reset` or `none`). Its `sessions` says how each journey that needs a signed-in user was walked. |

## See also

- [`codelead rebuild init`](codelead-rebuild-init.md): makes the copy.
- [`codelead model`](codelead-model.md): writes the draft in the old application.
- [`codelead rebuild run`](codelead-rebuild-run.md): the run that walks the copy.
- [The rebuild](../modernization/rebuild.md#the-journeys-from-three-sources)
- [The System Model](../modernization/system-model.md)
- [Journeys format](../reference/journeys-format.md)
- [Passwords](../analyst/passwords.md)
