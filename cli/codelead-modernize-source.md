---
title: codelead modernize source
description: Record how CodeLead starts the old application, so that it can start it when a step needs it running, and stop it after. For a page or a script, say what the folder's files let CodeLead infer.
kind: reference
area: cli
date: 2026-11-20
---

# codelead modernize source

**Applies to:** CodeLead 0.1 and later

`codelead modernize source` records how CodeLead starts the old application: the program to run, its arguments, and the address where it answers. The `read` stage then starts the application for the Explorer's crawl, and stops it after. The recorder and the proof of the journeys do the same.

## Name

`codelead modernize source` - Records the old application's run profile.

## Synopsis

```console
codelead modernize source --command <EXE> [--args <WORDS>...] --url <URL> [--ready <PATH>]
                          [--cwd <FOLDER>] [--start-ms <MS>] [--env <NAME=VALUE>...] [--no-allow]
                          [--use-address] [--json] [-- <WORDS>...]
codelead modernize source --preset iis-express|dotnet-run --url <URL> [--project <NAME>]
                          [--no-allow] [--use-address] [--json]
codelead modernize source --allow|--no-allow [--json]
codelead modernize source --show
codelead modernize source --clear [--json]
codelead modernize source --detect --json [--url <URL>] [--project <NAME>] [--preset <NAME>]
codelead modernize source -h|--help
```

## Description

The **run profile** of the old application says how to start it on this machine. CodeLead keeps it under `modernization.source` in `.codelead/config.json`. See [Start the old application for CodeLead](../modernization/source-run-profile.md) and [Run profile](../reference/run-profile.md).

When the profile is recorded and allowed, the `read` stage of [`codelead modernize start`](codelead-modernize-start.md) does this:

1. It starts the application with the command.
2. It waits for at most `--start-ms` milliseconds, until the `--ready` path answers. A page, a redirect or a sign-in challenge counts: HTTP 200 to 399, 401 or 403. A server error (5xx) is not ready.
3. The [Explorer](../analyst/explore-an-application.md) crawls the application.
4. It stops the application. An application that already answered before the stage is never stopped.

Two more commands start it from the profile and stop it when they end, also when you press Ctrl+C:

- [`codelead analyst record --base <URL>`](../analyst/reference/analyst-record.md), in the old application's folder;
- [`codelead rebuild journeys --prove`](codelead-rebuild-journeys.md), in the rebuild. The step that sets up the rebuild makes the same proof, with your yes.

The profile is used only when its address is the one that the command reads. `localhost` and `127.0.0.1` count as two addresses. For another address, CodeLead starts nothing: it uses what answers there, or waits for you when nothing does.

**With no profile**, start the application yourself. When the address is `http` on this machine and nothing answers there, the `read` stage waits for you before any crawl.

**Recording the profile is your yes** to CodeLead starting the application. With `--no-allow`, the profile is kept, but CodeLead starts nothing: the `read` stage waits for you to start the application.

Run [`codelead init`](codelead-init.md) in the folder first: `source` refuses in a folder with no CodeLead configuration.

> [!NOTE]
> **New to this?** An old ASP.NET application does not start by itself. On Windows, Visual Studio starts it with IIS Express. The run profile tells CodeLead the same thing, so that the Explorer can see the application's screens.

### One executable, never a shell line

`--command` names one executable, on the `PATH` or as a path. The arguments go in `--args`, or after `--` when they start with `-`. CodeLead never runs a shell line. `--command "dotnet run"` is refused, because it holds a space.

For your own command:

```console
codelead modernize source --url http://localhost:5080/ --command dotnet -- run --project <web project>.csproj --urls http://localhost:5080
```

### The ways CodeLead knows by name

A **preset** is a way to start an application that CodeLead can compose by itself. Name it with `--preset`. The list grows as CodeLead supports more technologies:

| Technology | Way | `--preset` | What it starts |
|---|---|---|---|
| .NET Framework | IIS Express | `iis-express` | A .NET Framework web application, served by IIS Express on Windows. |
| .NET (Core, 5 and later) | dotnet run | `dotnet-run` | An SDK-style .NET web application, started with dotnet run on Windows, macOS or Linux. |

For any other application, give your own command with `--command`. `--detect --json` gives the same list, and says which ways can be used on this machine for your project.

### The IIS Express preset

On Windows, `--preset iis-express` composes the profile for you: `iisexpress.exe /path:<the web project's folder> /port:<the URL's port>`. The preset runs on Windows only. On another system it is refused, with the `dotnet run` line to use instead.

> [!TIP]
> **For experienced users:** IIS Express answers 400 to `127.0.0.1`, so the preset's URL uses `localhost`. An absolute path in `--command` can hold spaces, as in `C:\Program Files (x86)\…`.

### The dotnet run preset

`--preset dotnet-run` is for an SDK-style web project, on Windows, macOS and Linux. It composes `dotnet run --project <the web project's file> --urls <the URL>`. It needs `dotnet` on the `PATH`. It is refused for a .NET Framework project, and for a project that names several frameworks. When the project's file does not say that it builds a program, the profile is recorded with a note that says what is missing.

The preset gives the address to the application with `--urls`. An application that sets its own address in its code or its settings can ignore it. The application then does not answer at the URL, and the step that needs it says so. Give `--url` the address that the application uses, or record your own command.

### What CodeLead can infer

`--detect --json` is for a page or a script. It reads the folder's files and prints one JSON object. It writes nothing and starts nothing. Its only call is one request to the address, when the address is `http` on this machine, to see whether something answers.

```json
{
  "schema": "codelead.source-detect/1",
  "projects": [{ "name": "Books.Api", "file": "Books.Api/Books.Api.csproj", "kind": "sdk" }],
  "project": "Books.Api",
  "preset": "dotnet-run",
  "presets": [
    { "id": "iis-express", "label": "IIS Express", "group": ".NET Framework", "about": "A .NET Framework web application, served by IIS Express on Windows.", "usable": false, "why": "IIS Express runs on Windows, and this machine is macOS." },
    { "id": "dotnet-run", "label": "dotnet run", "group": ".NET (Core, 5 and later)", "about": "An SDK-style .NET web application, started with dotnet run on Windows, macOS or Linux.", "usable": true, "why": null }
  ],
  "url": "http://localhost:5101/",
  "urlFrom": "launch-settings",
  "otherPorts": [],
  "commandWords": "dotnet run --project Books.Api/Books.Api.csproj --urls http://localhost:5101",
  "answering": "none",
  "needs": [],
  "notes": [],
  "recorded": null,
  "problems": []
}
```

| Key | What it holds |
|---|---|
| `projects` | The .NET web projects of the folder. `kind` is `framework` (.NET Framework), `sdk` (an SDK-style program on .NET) or `unknown`. It is `unknown` when the project's own file does not say enough: no target framework, a library, or no sign that it builds a program. CodeLead then infers no preset, and you choose one. |
| `project` | The project that the rest is about: the one that `--project` names, the only one, or the one that the program works on. Else `null`: CodeLead never chooses among several. |
| `preset` | The preset that fits the project and can be used here, or `null`. With `--preset`, the one that you picked: the command, the needs and the notes are then for it. |
| `presets` | Every way of the list above, in its order. `group` is the technology, and `about` says what the way starts. `usable` says whether it can be used here, and `why` says why not. |
| `url`, `urlFrom` | The address, and where it comes from: `typed` (`--url`), `profile` (the recorded one), `program` (the program's address), `project-file` or `launch-settings`. The typed address always wins. A recorded address is used only for the project that it was recorded for. For another project, the address comes from that project's files. An `https` address is never offered. |
| `otherPorts` | The other `http` ports that the project's files name, with where each was read: the file from this folder, then the place in it, such as `Books.Api/Properties/launchSettings.json, the profile http`. |
| `commandWords` | The command as it would be recorded. |
| `answering` | What answers at the address now: `ready`, `other` (something answers, and it is not ready) or `none`. `null` with no address. |
| `needs` | What you must give before a profile can be recorded: `project`, `preset` or `url`. |
| `notes` | Things to know. They stop nothing. |
| `recorded` | The recorded profile, in words, or `null`. A word that looks like a password or a key is shown as `<redacted>`, and the environment is never shown. |
| `problems` | Why the recorded profile is refused, or why none can be recorded here. Also why the preset or the project that you named cannot be used. |

The notes have a `code` and `words`:

| Code | It says |
|---|---|
| `not-built` | IIS Express serves what the build made, and the build's result is not there. |
| `executable-missing` | The program that the preset needs is not on this machine. |
| `port-differs` | You typed another port than the one in the project's files. |
| `address-not-served` | CodeLead cannot start the application at that address: it is `https`, on another machine or without a port. Or IIS Express answers at `localhost` only. |
| `https-only` | The project's files name an `https` address and no `http` one. CodeLead starts the application on `http` only, so you give the address. |
| `port-unusable` | Browsers refuse this port, for example 6000. CodeLead cannot use it either. Choose another. |
| `project-unclear` | You chose `dotnet-run`, and the project's file does not say that `dotnet run` starts it. The words name what is missing. A recording gives this note too. |
| `address-differs` | Only after a recording: the program reads another address than the profile's. |
| `shared-localdb` | The settings give the LocalDB database a fixed name beside a file. It could collide with another copy of the folder. |

### The answer of a recording

With `--json`, a recording, `--allow` or `--no-allow` alone, and `--clear` print one JSON object in place of the words. `ok` is `false` when the command was refused, and `refused` says why:

```json
{
  "schema": "codelead.source-detect/1",
  "ok": true,
  "recorded": {
    "commandWords": "dotnet run --project Books.Api/Books.Api.csproj --urls http://localhost:5101",
    "url": "http://localhost:5101/",
    "ready": "/",
    "allowed": true
  },
  "notes": [],
  "refused": []
}
```

The command is part of the modernization program, which is in CodeLead's Pro plan. In a folder without the Pro plan, it is refused before anything runs, with exit code 2. See [Licence and plans](../concepts/licence-and-plans.md).

## Arguments

- **`<WORDS>...`**

  The application's arguments after `--`: the ones that start with `-`.

## Options

- **`--command <EXE>`**

  The executable that starts the application: one, on the `PATH` or as a path. Never a shell line.

- **`--args <WORDS>...`**

  Its arguments. The ones that start with `-` go after `--`.

- **`--url <URL>`**

  Where the application answers on this machine: `http://localhost:<port>/`.

- **`--ready <PATH>`**

  A path that answers once the application is up. The default is `/`. The application counts as ready when the path answers HTTP 200 to 399: a page, or a redirect such as one to the sign-in page. A 401 or a 403, a sign-in challenge, counts too. CodeLead does not follow the redirect. No answer, a 5xx or another status is not ready.

- **`--cwd <FOLDER>`**

  Where the application runs, inside this folder. The default is this folder.

- **`--start-ms <MS>`**

  How long the application may take to answer, in milliseconds. The default is 120000 (2 minutes).

- **`--env <NAME=VALUE>...`**

  Environment variables to set for the application, over CodeLead's environment. Put a secret here, never in an argument. See [Secrets](../reference/run-profile.md#secrets-in-the-profile).

- **`--preset <NAME>`**

  `iis-express`: the folder's web project served by IIS Express, on Windows: `iisexpress.exe /path:<its folder> /port:<the URL's port>`. `dotnet-run`: an SDK-style web project on any system: `dotnet run --project <its file> --urls <the URL>`.

- **`--project <NAME>`**

  The web project that the preset serves, when the folder holds several.

- **`--allow`**

  Your yes to CodeLead starting and stopping the application. Recording a profile gives it already. Alone, it gives your yes to the recorded profile, and changes nothing else in the file.

- **`--no-allow`**

  Records the profile without your yes. CodeLead starts nothing, and the `read` stage waits for you to start the application. Alone, it takes your yes from the recorded profile, and changes nothing else in the file.

- **`--use-address`**

  With a profile to record: the program reads the profile's address from now on. The two change together, or neither does. It is refused while a stage runs, and when the port is one of the rebuild's own servers.

- **`--show`**

  Prints the run profile.

- **`--clear`**

  Takes the run profile out of the configuration.

- **`--detect`**

  With `--json`: says what the folder's files let CodeLead infer, and what you must give. It takes `--url`, `--project` and `--preset`. It writes nothing and starts nothing. See [What CodeLead can infer](#what-codelead-can-infer).

- **`--json`**

  With `--detect`, a profile to record, `--allow` or `--no-allow` alone, or `--clear`: prints the answer as one JSON object, `codelead.source-detect/1`.

## Examples

- Record how to start an SDK-style project with the preset:

  ```console
  codelead modernize source --preset dotnet-run --url http://localhost:5101/
  ```

  <!-- described, not captured -->
  ```output
  The old application's run profile is recorded in .codelead/config.json (modernization.source):
    command: dotnet run --project Books.Api/Books.Api.csproj --urls http://localhost:5101
    answers at: http://localhost:5101/ (ready when / answers with a page, a redirect or a sign-in challenge (HTTP 200 to 399, 401 or 403), within 120 s)
    allowed: yes, CodeLead starts it when it is needed (the read stage's Explorer crawl, the recorder, the proof of the journeys) and stops it after
  Then: codelead modernize start (or codelead modernize run read): the read stage starts the application for the Explorer's crawl and stops it after.
  ```

- Record the same with your own command:

  ```console
  codelead modernize source --url http://localhost:5080/ --command dotnet -- run --project WebApplication1/webapp.csproj --urls http://localhost:5080
  ```

  <!-- described, not captured -->
  ```output
  The old application's run profile is recorded in .codelead/config.json (modernization.source):
    command: dotnet run --project WebApplication1/webapp.csproj --urls http://localhost:5080
    answers at: http://localhost:5080/ (ready when / answers with a page, a redirect or a sign-in challenge (HTTP 200 to 399, 401 or 403), within 120 s)
    allowed: yes, CodeLead starts it when it is needed (the read stage's Explorer crawl, the recorder, the proof of the journeys) and stops it after
  Then: codelead modernize start (or codelead modernize run read): the read stage starts the application for the Explorer's crawl and stops it after.
  ```

- Record a profile, but start the application yourself:

  ```console
  codelead modernize source --url http://localhost:5080/ --command dotnet --no-allow -- run
  ```

  <!-- described, not captured -->
  ```output
  The old application's run profile is recorded in .codelead/config.json (modernization.source):
    command: dotnet run
    answers at: http://localhost:5080/ (ready when / answers with a page, a redirect or a sign-in challenge (HTTP 200 to 399, 401 or 403), within 120 s)
    allowed: no, CodeLead does not start it: start it by hand before the read stage, the recordings and the proof of the journeys, or give your yes with codelead modernize source --allow
  Then: codelead modernize start (or codelead modernize run read): the read stage waits for you to start the application.
  ```

- Show the profile, then take it out:

  ```console
  codelead modernize source --show
  codelead modernize source --clear
  ```

  <!-- described, not captured -->
  ```output
  The old application's run profile (modernization.source in .codelead/config.json):
    command: dotnet run --project WebApplication1/webapp.csproj --urls http://localhost:5080
    answers at: http://localhost:5080/ (ready when / answers with a page, a redirect or a sign-in challenge (HTTP 200 to 399, 401 or 403), within 120 s)
    allowed: yes, CodeLead starts it when it is needed (the read stage's Explorer crawl, the recorder, the proof of the journeys) and stops it after
  The run profile is taken out of .codelead/config.json: the program starts nothing; the read stage's Explorer crawls the address the state file names (codelead modernize start without --base names none).
  ```

- Try the IIS Express preset on a Mac. It is refused, with the line to use instead:

  ```console
  codelead modernize source --preset iis-express --url http://localhost:5080/
  ```

  ```output
  Refused: IIS Express runs on Windows, and this machine is macOS: run the preset on the Windows machine the application runs on, or record another way to start it here (an SDK project: codelead modernize source --url http://localhost:5080/ --command dotnet -- run --project <web project>.csproj --urls http://localhost:5080).
  ```

- Give a shell line as the command. It is refused:

  ```console
  codelead modernize source --command "dotnet run" --url http://localhost:5080/
  ```

  ```output
  Refused: The program is one executable (its name, or a path without spaces), not a whole command line: its arguments are given apart from it.
  …
  ```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The profile was recorded, shown or taken out, or `--detect` read the folder. A folder with no CodeLead configuration can be read too: `problems` then says to initialize it. |
| `2` | The profile was refused, or there is none yet for `--allow` or `--no-allow`: a missing `--url`, a shell line, a preset on the wrong system, a port that browsers refuse, such as 6000, a folder with no CodeLead configuration, a folder without the Pro plan, or `--use-address` while a stage runs or with a port of the rebuild. Nothing was recorded. With `--json`, the words are in `refused`, or in `problems` with `--detect`. |

## Files

`source` reads and writes `modernization.source` in `.codelead/config.json`. With `--use-address`, it also writes the application's address in `.codelead/modernization.json`.

## See also

- [Start the old application for CodeLead](../modernization/source-run-profile.md)
- [Run profile](../reference/run-profile.md)
- [`codelead modernize start`](codelead-modernize-start.md): the stage that starts the application.
- [Explore an application](../analyst/explore-an-application.md)
- [Build .NET Framework projects on Windows](../how-to/build-on-windows.md)
