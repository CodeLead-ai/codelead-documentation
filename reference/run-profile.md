---
title: Run profile
description: How CodeLead starts an application for a walk - the old application's profile in modernization.source, with the iis-express and dotnet-run presets, and the rebuild's run block, codelead.run-profile/1, key by key.
kind: reference
area: reference
date: 2026-11-20
---

# Run profile

**Applies to:** CodeLead 0.1 and later

A **run profile** tells CodeLead how to start an application on this machine, where it answers, and when it is ready. CodeLead starts the application for a stage that needs it running, such as the Explorer's crawl or a [walk](../modernization/walk-and-parity.md), and stops it after. There are two profiles: one for the old application, and one for the rebuilt application. This page describes both.

| Profile | Where | Schema | Written by |
|---|---|---|---|
| [The old application's](#the-old-applications-run-profile) | `modernization.source` in the old application's `.codelead/config.json` | none of its own | [`codelead modernize source`](../cli/codelead-modernize-source.md), `/modernize --source` |
| [The rebuild's](#the-rebuilds-run-profile) | the `run` block of `docs/codelead/rebuild/rebuild.json` in the rebuild | `codelead.run-profile/1` | [`codelead rebuild init`](../cli/codelead-rebuild-init.md), then you |

A plain repository that walks its specs after a landing uses a third file of the same shape, `.codelead/run.json`. See [Run file for specification runs](run-file.md).

## Rules for every command of a profile

A command in a profile is one executable and its arguments. CodeLead starts it without a shell, so that a profile can never run something that you did not write.

- **`command`** names one executable, on the `PATH` or as a path. A command with a space is refused, with one exception: an absolute path, such as `C:\Program Files\IIS Express\iisexpress.exe`, may hold spaces and brackets.
- **`args`** holds the arguments, one word each.
- A command with a shell operator is refused: `; & | < > $ ( ) ' " * ? { } [ ] # ! % ^` and the backtick.
- On Windows, `npm`, `npx` and a `.cmd` file run through `cmd.exe`. An argument that holds a space, a quote or `& | < > ^ %` is refused there.
- **`cwd`** is a folder inside the repository, relative to its root. A path that leaves the repository is refused.
- **`env`** sets variables over CodeLead's own environment. **`unsetEnv`** takes variables out of it. A name cannot be in both.
- **The walk's accounts.** Some journeys sign in by their own steps, against a fake directory that the API holds for Development. CodeLead then gives the API the walk's accounts when it starts it. They are in that process's environment only. Nothing is written to a file. An account may have no roles: the fake directory must accept an account given without a `Roles` key.
- **CodeLead's own sign-in check.** Once the API answers, CodeLead signs the walk's first account in at the API's sign-in route itself. This check is built in, so it needs no entry in `checks`. When the API refuses the account, the walk is not run: the part is `not walked (check-failed)`, and the part is not blamed. The password is never written or shown.
- A key that starts with `//` is a comment. CodeLead passes over it.
- A profile with a problem is refused whole. CodeLead says every problem in plain words, and starts nothing.

## The old application's run profile

The old application's profile lives in its own configuration, under `modernization.source`. The Read stage of the [modernization program](../modernization/the-program.md) starts the application from it for the Explorer. It waits until the application answers, and stops it when the crawl ends. The recorder and the proof of the journeys start it in the same way. See [Start the old application for CodeLead](../modernization/source-run-profile.md).

| Key | Type | Required | What it does |
|---|---|---|---|
| `command` | string | Yes | The executable that starts the application, for example `dotnet` or `iisexpress.exe`. |
| `args` | list of strings | No | Its arguments. |
| `cwd` | string | No | Where it runs, inside the repository. |
| `env` | object | No | Variables set for it. |
| `unsetEnv` | list of strings | No | Variables taken out for it. |
| `url` | string | Yes | Where it answers: `http://localhost:<port>/` or `http://127.0.0.1:<port>/`, nothing after the port. |
| `ready` | string | No | The path that answers once it is up, starting with `/`. The default is `/`. The application is ready when the path answers HTTP 200 to 399, 401 or 403: a page, a redirect (not followed) or a sign-in challenge. No answer, a 5xx or another status is not ready. |
| `startMs` | whole number, 1000 or more | No | How long it may take to answer `ready`, in milliseconds. The default is 120000: IIS Express compiles the site on its first request. |
| `allowed` | boolean | No | Your yes to CodeLead starting the application. Absent or `false`, nothing is started, and the stage waits for you to start it. |

When the address already answers before the stage, CodeLead uses the application as it is, and never stops it.

### Example: an SDK-style project

The command:

```console
codelead modernize source --url http://localhost:5080/ --command dotnet -- run --project WebApplication1/webapp.csproj --urls http://localhost:5080
```

writes this block:

```json
"modernization": {
  "source": {
    "command": "dotnet",
    "args": ["run", "--project", "WebApplication1/webapp.csproj", "--urls", "http://localhost:5080"],
    "url": "http://localhost:5080/",
    "allowed": true
  }
}
```

and prints it in words:

<!-- described, not captured -->
```output
The old application's run profile is recorded in .codelead/config.json (modernization.source):
  command: dotnet run --project WebApplication1/webapp.csproj --urls http://localhost:5080
  answers at: http://localhost:5080/ (ready when / answers with a page, a redirect or a sign-in challenge (HTTP 200 to 399, 401 or 403), within 120 s)
  allowed: yes, CodeLead starts it when it is needed (the read stage's Explorer crawl, the recorder, the proof of the journeys) and stops it after
```

### Secrets in the profile

Put a secret in an environment variable, not in an argument. `env` in the profile sets one. A secret that is set on the machine already does not need to be in the profile at all.

CodeLead never shows the values of `env`. In the command, it hides what it can tell is a secret:

- the value after an option whose name says so, such as `--password`, `--db-pass`, `--token` or `--api-key`;
- a password inside a connection string or an address;
- a key that has the shape of a known kind of key.

It cannot know that the value after `-p` is a password, so it shows that one. When a profile is refused, the words say where the fault is, never the value.

### The iis-express preset

`--preset iis-express` composes the profile that serves the web project with IIS Express, as Visual Studio does. It runs on Windows only.

```console
codelead modernize source --preset iis-express --url http://localhost:5080/
```

<!-- described, not captured -->
```json
"source": {
  "command": "C:\\Program Files\\IIS Express\\iisexpress.exe",
  "args": ["/path:<your project>\\WebApplication1", "/port:5080"],
  "url": "http://localhost:5080/",
  "allowed": true
}
```

- The executable is `IIS Express\iisexpress.exe` under the `ProgramFiles` folder, else under `ProgramFiles(x86)` when only that one holds it. When neither holds it, the profile is still written, with a note to install IIS Express or to correct the path.
- `/path:` is the web project's folder, as an absolute path. With several web projects, name one with `--project <NAME>`.
- The address must use `localhost`. IIS Express answers `400 Invalid Hostname` to `127.0.0.1`, so the preset refuses it.
- On another system the preset is refused, with the line for an SDK-style project instead:

```output
Refused: IIS Express runs on Windows, and this machine is macOS: run the preset on the Windows machine the application runs on, or record another way to start it here (an SDK project: codelead modernize source --url http://localhost:5080/ --command dotnet -- run --project <web project>.csproj --urls http://localhost:5080).
```

### The dotnet-run preset

`--preset dotnet-run` composes the profile that starts an SDK-style web project, on every system. The block is the one of the example with `dotnet` above, with the web project's own file. It is refused for a .NET Framework project, and for a project that names several frameworks. An application that sets its own address can ignore `--urls`.

`codelead modernize source --show` prints the profile, and `--clear` takes it out. `--no-allow` records the profile without your yes.

## The rebuild's run profile

The rebuild's profile is the `run` block of the [rebuild manifest](rebuild-manifest.md). It starts the new API and the new web application for the acceptance walk of each part, and it holds what an unattended [`codelead rebuild run`](../cli/codelead-rebuild-run.md) reads. Without the block, acceptance by walking is off.

`codelead rebuild init --identity keep --database sample-seed` writes this block for the Basic Store sample. The time zone is the machine's:

<!-- described, not captured -->
```json
"run": {
  "schema": "codelead.run-profile/1",
  "api": { "command": "npm", "args": ["run", "api:dev"], "url": "http://localhost:5080", "ready": "/health", "startMs": 180000 },
  "web": { "command": "npm", "args": ["run", "dev"], "url": "http://localhost:3000", "ready": "/", "env": { "NEXT_PUBLIC_API_URL": "http://localhost:5080" } },
  "journeys": "docs/codelead/rebuild/journeys.json",
  "parking": { "attempts": 3 },
  "clock": { "timeZone": "America/Los_Angeles" },
  "reset": { "command": { "command": "node", "args": ["scripts/reset-sample-seed.mjs"] }, "allowed": true },
  "unattended": { "maxParts": "all", "maxCostUsd": 20, "maxMinutes": 480, "repairsPerSession": 8 },
  "dependencies": { "approval": "required" }
}
```

`rebuild init` says it in one line:

```output
Run profile: API npm run api:dev on http://localhost:5080, web npm run dev on http://localhost:3000; clock America/Los_Angeles; parking after 3 attempts; day reset node scripts/reset-sample-seed.mjs; limits: all parts, 8 hours, $20 in paid calls.
```

The limits are set on the page, not in this file. See [run.unattended](#rununattended).

The ports are the template's, unless the old application answers on one of them. Then `rebuild init` moves the port, and its `Ports:` line says so. With the program's address `http://localhost:5080/`, the API moves to 5081: `api.url` and `NEXT_PUBLIC_API_URL` both read `http://localhost:5081`. See [`codelead rebuild init`](../cli/codelead-rebuild-init.md#the-ports).

When the rebuild signs users in with a cookie, the block can also hold a check of the API's CORS policy. See [checks](#checks).

`docs/` is outside the code stamp: a change to the profile never makes a stored walk stale.

### The keys of run

| Key | Type | Required | What it holds |
|---|---|---|---|
| `schema` | string | Yes | `codelead.run-profile/1`. |
| `api` | server | Yes | How to start the new API. |
| `web` | server | Yes | How to start the new web application. |
| `checks` | list | No | What must answer besides the ready paths. |
| `journeys` | string | No | The journeys file, relative to the root. The default is the walk's own. |
| `acceptance.repairRounds` | whole number, 0 to 10 | No | The repair rounds that a walk may drive after it refused a part. |
| `parking.attempts` | whole number, 1 to 20 | No | After how many attempts that did not land a part is parked. The default is 3. A part is parked sooner when the patch check refused two attempts in a row with the same problems, on the same request. Its reason then says `the patch check refused the same change twice: <problem>`. |
| `clock` | object | No | The server's time zone and, with consent, how CodeLead sets the clock. |
| `reset` | object | No | What puts the data back before every journey. |
| `models` | object | No | The model ladder. |
| `unattended` | object | No | What an unattended run reads. |
| `lanes` | object | No | How lane runs claim their lanes. |
| `parallel` | `sequential` or `maximize` | No | The plan's preference. The default is `sequential`. `maximize` is noted in the plan, and changes nothing yet. |
| `dependencies` | object | No | Whether the build starts only on an approved dependency list. See [dependencies](#dependencies). |

The plan reads `parking`, `models`, `unattended` and `lanes` with or without the rest of the block.

### A server: api and web

| Key | Type | Required | What it does |
|---|---|---|---|
| `command`, `args`, `cwd`, `env`, `unsetEnv` | | `command` | As in [the rules](#rules-for-every-command-of-a-profile). |
| `url` | string | Yes | `http://localhost:<port>` or `http://127.0.0.1:<port>`. The two servers need different ports. |
| `ready` | string | No | The path that answers 200 once the server is up. The default is `/`. |
| `startMs` | whole number, 1000 or more | No | How long the server may take. The default is 120000 for the API and 60000 for the web application. |
| `restartWhen` | list of patterns | No | Changed paths that restart a server kept between walks, written as `.gitignore` patterns. The API starts again for every walk anyway. |
| `prepare` | command | No | A step that runs to its end before every start, such as a production build. It takes `timeoutMs`, 180000 by default. |

### checks

Each check runs once the server that it names is ready:

| Key | Type | What it holds |
|---|---|---|
| `name` | string | The words that a failed check is reported by. Unique. |
| `method` | string | An HTTP method, such as `OPTIONS`. |
| `url` | string | An address on the API's or the web server's port. |
| `headers` | object | Optional request headers. |
| `expect` | whole number, 100 to 599 | The status that it must answer. |
| `expectHeaders` | object | Optional headers that the answer must carry, each with this value. The name is compared without case, and the value as written. |

Example: the browser's preflight request to the API, which the web application's calls depend on:

```json
"checks": [
  { "name": "CORS preflight", "method": "OPTIONS", "url": "http://localhost:5080/api/products", "headers": { "Origin": "http://localhost:3000", "Access-Control-Request-Method": "GET" }, "expect": 204 }
]
```

A status alone does not tell whether the API lets the web application send its session's cookie. `expectHeaders` does. `codelead rebuild init` writes such a check when three things hold:

- the System Model reads a sign-in action in the old code, so the rebuild signs users in with a cookie;
- the identity answer is `keep`;
- the API and the web application answer at two origins. An origin is the scheme, the host and the port, so two ports are two origins.

With the API moved to 5081, as [above](#the-rebuilds-run-profile), the check reads:

<!-- described, not captured -->
```json
"checks": [
  {
    "name": "the SPA's origin may call the API with the session's cookie",
    "method": "OPTIONS",
    "url": "http://localhost:5081/api/me",
    "headers": { "Origin": "http://localhost:3000", "Access-Control-Request-Method": "GET" },
    "expect": 204,
    "expectHeaders": { "Access-Control-Allow-Origin": "http://localhost:3000", "Access-Control-Allow-Credentials": "true" }
  }
]
```

A check whose answer lacks a header fails with its words, for example `answered HTTP 204 without Access-Control-Allow-Credentials: true`. The `Run profile:` line of `rebuild init` names the check: `the check "the SPA's origin may call the API with the session's cookie" (OPTIONS http://localhost:5081/api/me, before every walk)`.

### clock

| Key | Type | What it holds |
|---|---|---|
| `timeZone` | string, required | The server's time zone, an IANA name such as `Europe/Berlin`, or `UTC`. The walk reads the server's day in it. |
| `control` | `command` | Declares that CodeLead sets the clock for a journey that needs it. |
| `set` | command | Sets the clock. `{time}` in its arguments stands for the wall time in the server's zone, such as `2026-10-09T23:58:00`. It must hold `{time}`. |
| `restore` | command | Puts the clock back after the journey. |
| `allowed` | boolean | The operator's consent to set this machine's clock. Without it nothing is run, and those journeys are listed, not walked. |

A command of `clock` and of `reset` is either a line, split at spaces and never given to a shell, or an object `{ command, args, cwd, env, unsetEnv }`. A line cannot hold a quote.

### reset

| Key | Type | What it holds |
|---|---|---|
| `command` | command, required | What puts the application's data back where the recorded journeys found it, before every journey. |
| `allowed` | boolean | The operator's consent to run it. Without it nothing is run. |

A reset may take 120 seconds. When it takes longer, CodeLead stops it and tries it again, up to three times, 15 seconds apart. It does the same when the reset cannot start. Stop is honoured between two tries. A reset that ends with an error of its own is not tried again: it said why, and it would say the same again.

A reset that is stopped ends with every process it started, a child of its own too, before it is tried again. When one of them cannot be ended, the reset is not tried again beside it, and the words say so.

When the last try fails too, the words say how many tries were made. They give the reset's own last lines, or say that it printed nothing. For example:

```output
node scripts/reset-sample-seed.mjs: node was stopped after 120 s (tried 3 times, 15 s apart; it printed nothing)
```

### run.models

The model ladder of a rebuild run. A part climbs from the compose rung to the repair rung, then to an intervention, then to a person. Without `models` and without a `CODELEAD_LADDER_*` variable, the ladder is off.

| Key | Type | What it holds |
|---|---|---|
| `compose` | `{ provider, model }` | The model that composes the parts. Absent: the roles as configured. |
| `repair` | `{ provider, model, after }` | The model that a part climbs to once its repair rounds run out or it parks. `after` is `rounds`. Absent: the compose model. |
| `intervene` | `{ provider, model, effort, maxTurns, maxCostUsd, maxMinutes }` | The model that takes a part over once the repair rung failed too. The defaults are 40 turns, 5 dollars and 60 minutes, at most 200, 100 and 480. In a run, it starts only when the run's own limits leave at least its dollars and its minutes. Otherwise it waits for a run with more left. Absent: the repair model at the highest effort that its provider takes. |
| `escalate` | `{ stopsAfter, then }` | The tries that the repair rung gets, 2 by default and at most 10, and what follows: `ask`, a person's turn. |

A provider is a name of the `providers` of the rebuild's [configuration](configuration.md#providers). The `CODELEAD_LADDER_*` variables override each field for one run. See [Environment variables](environment-variables.md#the-model-ladder).

You do not write this block by hand. [`codelead rebuild init`](../cli/codelead-rebuild-init.md#the-stronger-model) writes it from the stronger model: by default the old application's repair model. The page, or `codelead modernize answer rebuildStronger=…`, changes it later. Both write the repair rung and an intervention at effort high:

```json
"models": { "repair": { "provider": "remote-provider", "model": "big-model" }, "intervene": { "effort": "high" } }
```

The run reads the block again before each part, as it reads the limits. A change counts from the next part, once its stronger model answers. A stronger model that does not answer at the run's start never refuses the run. The ladder is off for that run, and the next run checks it again. A part that landed with its repair rounds unused climbs too, as one whose rounds ran out.

### run.unattended

What [`codelead rebuild run`](../cli/codelead-rebuild-run.md) reads. Every key is optional.

The first three keys are Build and verify's limits. You set them on the page, before a run and while it runs. CodeLead writes them here for you. You never edit them by hand:

- The run reads them again before each part. A change made while it runs counts from its next part. The part in work keeps the limits it started with.
- When time runs out, the run finishes the call in flight and checks its work. When the paid calls reach their limit, [free work continues](../cli/codelead-rebuild-run.md#the-limits) until the queue runs out of free steps or another limit ends the run.
- The command's own options win over them for that whole run.
- An absent key means no limit, as before. A manifest from an earlier CodeLead keeps its numbers.
- `"all"` and `"none"` are new words. An earlier CodeLead refuses a manifest that holds them.

| Key | Type | What it holds |
|---|---|---|
| `maxParts` | whole number, 1 to 500, or `"all"` | The most parts that one run takes. `"all"`: no limit on parts. The default of a new rebuild is `"all"`. |
| `maxCostUsd` | number from 0 to 1000, or `"none"` | The most the run may spend in dollars. `0` allows only free work such as judging parts again, finishing saved checks and using local models. `"none"` removes the cost limit. The default of a new rebuild is 20. |
| `maxMinutes` | whole number, 1 to 10080, or `"none"` | The longest that the run may go on. `"none"`: no time limit. The default of a new rebuild is 480, eight hours. |
| `notBuiltInARow` | whole number, 1 to 50 | The run stops when this many parts in a row are not built. The default is 5. |
| `waitForModelsMinutes` | whole number, 0 to 1440 | How long the run waits for a model server that stopped answering. The default is 60. |
| `cleanTree` | boolean | `true` refuses to start on a tree with uncommitted changes to its code. What an earlier run landed and left uncommitted is the run's own: the run commits it first, when its commits are on. With its commits off, the run is refused at its checks. When that commit fails, or the tree still holds changes after it, the run stops before any model call (`tree-not-clean`). |
| `repairsPerSession` | whole number, 0 to 20 | The most repair rounds that one session takes. The default is 8. |
| `credentials` | string | The file that the walk reads the accounts' passwords from, outside the repository. `~/` is your home folder. |
| `env` | object | CodeLead's own switches for the run, `CODELEAD_*` names only. A name that holds `PASSWORD`, `SECRET`, `TOKEN`, `API_KEY` or `PRIVATE` is refused, because the profile is committed. |

Example:

```json
"unattended": {
  "maxParts": "all",
  "maxCostUsd": 20,
  "maxMinutes": 480,
  "cleanTree": true,
  "repairsPerSession": 8,
  "credentials": "~/.codelead/walk-credentials.json",
  "env": { "CODELEAD_SKIP_PREFLIGHT": "1", "CODELEAD_CHECKPOINT_COMMITS": "1" }
}
```

### lanes

| Key | Type | What it holds |
|---|---|---|
| `branches` | boolean | `true`: each lane run works on the branch `codelead/lane-<area>`, made from the current branch and left for a person to merge. The default is `false`. |
| `claimStaleMinutes` | whole number | How long another person's claim on a lane stays live with no heartbeat. The default is 720, twelve hours. |
| `sync` | boolean | Syncs the lanes' claims with the remote `origin`: a fetch before a lane is chosen, a push after each commit of a claim. On by default when the clone has `origin`. `false` turns it off. It never pulls or merges. |

### dependencies

The plan's dependencies say what each part needs before it can be built. A person reads them, changes them and approves them with [`codelead rebuild dependencies`](../cli/codelead-rebuild-dependencies.md).

| Key | Type | What it holds |
|---|---|---|
| `approval` | `"required"` | The build starts only on an approved list that did not change since. Where paid work starts, a person is asked. `codelead rebuild init` writes it for every new rebuild. |
| `approveUnattended` | boolean | `true`: a run that nobody attends approves a list that is not approved, or that changed, by itself. Its notes and its summary say so. The default is `false`: such a run does not start. |

Set `approveUnattended` with `codelead rebuild dependencies unattended on` (or `off`), or on the page with the answer `rebuildApproveUnattended=on`.

A rebuild made before approvals existed has no `dependencies` block. Its build is never stopped or asked. Its plan, its dry run and its list say once that the list is not approved, and how to approve it.

## A refused profile

A profile with problems is refused whole. Each problem names its key. For example, `codelead modernize source --show` says this of a profile that was written by hand:

```output
Refused: the run profile (modernization.source in .codelead/config.json) is refused: modernization.source.command "dotnet run" holds whitespace: it names one executable (on the PATH, or a path without spaces), and its arguments go in modernization.source.args.
```

Other examples of the words:

- `run.api.url and run.web.url both use port 5080: each server needs a port of its own.`
- `run.web.ready "health" is not a path on the server: it starts with "/" (for example "/health").`
- `run.unattended.env names CODELEAD_REPAIR_API_KEY, which holds a secret: the profile is committed with the repository, so a secret stays in the environment or the git-ignored .env.`

## See also

- [Start the old application for CodeLead](../modernization/source-run-profile.md)
- [`codelead modernize source`](../cli/codelead-modernize-source.md) and [`codelead rebuild init`](../cli/codelead-rebuild-init.md)
- [`codelead rebuild run`](../cli/codelead-rebuild-run.md) and [`codelead walk`](../cli/codelead-walk.md)
- [Rebuild manifest](rebuild-manifest.md)
- [Run file for specification runs](run-file.md)
- [Unattended runs and the run lock](../concepts/unattended-runs.md)
