---
title: Start the old application for CodeLead
description: Record how CodeLead starts the old application, so that the Read stage can start it for the Explorer and stop it after.
kind: how-to
area: modernization
date: 2026-11-20
---

# Start the old application for CodeLead

This guide records the old application's **run profile**: how CodeLead starts the application on this machine, and where it answers. With the profile, the Read stage starts the application for the Explorer, waits until it answers, and stops it when the Explorer is done. The recorder and the proof of the journeys do the same. Without it, you start the application yourself.

**In short**
- You record a run profile with a preset (IIS Express on Windows, or `dotnet run`), or with your own command.
- You know that recording the profile is your yes to CodeLead starting the application.
- You check the profile, and see what the Read stage does when the application does not answer.

## Before you begin

- Initialize CodeLead in the old application's folder: [`codelead init`](../cli/codelead-init.md), or **Initialize** in the extension. The profile is refused in a folder that has no CodeLead configuration.
- **Build the application first**. IIS Express serves what the build put in `bin`. On Windows, build the solution once in Visual Studio.
- Know the address where the application answers on this machine, for example `http://localhost:5080/`.

> [!NOTE]
> **New to this?** An old ASP.NET application does not start by itself. On Windows, Visual Studio starts it with IIS Express, a small web server. The run profile tells CodeLead how to do the same.

## Choose how CodeLead starts it

CodeLead knows some ways by name. Each is a **preset**. The list grows as CodeLead supports more technologies:

| Technology | Way | `--preset` | What it starts |
|---|---|---|---|
| .NET Framework | IIS Express | `iis-express` | A .NET Framework web application, served by IIS Express on Windows. |
| .NET (Core, 5 and later) | dotnet run | `dotnet-run` | An SDK-style .NET web application, started with dotnet run on Windows, macOS or Linux. |

When none of them starts your application, [record your own command](#record-a-profile-with-your-own-command). It works for any technology.

## Record the profile with the IIS Express preset

Use the preset for a .NET Framework web project on Windows.

1. Open a terminal in the old application's folder.
2. Run the preset with the address that you want:

   ```console
   codelead modernize source --preset iis-express --url http://localhost:5080/
   ```

   CodeLead composes the profile: `iisexpress.exe /path:<the web project's folder> /port:5080`, with IIS Express from the Program Files folder. When the folder holds more than one web project, name it with `--project <NAME>`.

> [!IMPORTANT]
> Use `localhost` in the address, not `127.0.0.1`. IIS Express answers `400 Invalid Hostname` to `127.0.0.1`, so the preset takes `localhost` only.

The preset runs on Windows only. On another system it is refused, with the line to use instead:

```output
Refused: IIS Express runs on Windows, and this machine is macOS: run the preset on the Windows machine the application runs on, or record another way to start it here (an SDK project: codelead modernize source --url http://localhost:5080/ --command dotnet -- run --project <web project>.csproj --urls http://localhost:5080).
```

## Record the profile with the dotnet run preset

Use this preset for an SDK-style web project, on Windows, macOS or Linux:

```console
codelead modernize source --preset dotnet-run --url http://localhost:5101/
```

CodeLead composes `dotnet run --project <the web project's file> --urls http://localhost:5101`. The preset is refused for a .NET Framework project.

> [!NOTE]
> An application that sets its own address in its code or its settings can ignore `--urls`. It then does not answer at the URL. Give `--url` the address that the application uses, or record your own command.

## Record a profile with your own command

Use your own command for any other way to start the application. Name one executable with `--command`. Put the arguments that start with `-` after `--`:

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

CodeLead never runs a shell line. A command with a space in it is refused:

```output
Refused: The program is one executable (its name, or a path without spaces), not a whole command line: its arguments are given apart from it.
```

> [!TIP]
> **For experienced users:** `--ready <PATH>` names the page that must answer before the application counts as ready (the default is `/`). It counts as ready on HTTP 200 to 399, 401 or 403: a page, a redirect or a sign-in challenge. A 5xx is not ready. `--start-ms <MS>` is how long to wait (the default is 120000). `--cwd <FOLDER>` and `--env NAME=value` set where and with what it runs.

## Record the profile without your yes

Recording a profile is your yes to CodeLead starting the application. To keep the profile and start the application yourself, add `--no-allow`:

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

To change your mind later, run `codelead modernize source --allow` or `codelead modernize source --no-allow` alone. Each changes only your yes. The command, the address and the rest of the profile stay as you recorded them.

## Check that it worked

1. Print the profile:

   ```console
   codelead modernize source --show
   ```

2. Run the Read stage. Start the program with [`codelead modernize start`](../cli/codelead-modernize-start.md), or run the stage again with `codelead modernize run read`. Without `--base`, the program takes the profile's address.

When it works, the stage's line says that CodeLead started the application and stopped it:

<!-- described, not captured -->
```output
  Done: The dossier: 34 files; the options' sequence T5 → T1 → T2 → T8; the Explorer crawled http://localhost:5080/ into analyst-recordings/<time> (the old application started from its run profile, and stopped after).
```

When the application does not answer within the time, or when the profile has no yes, the stage waits. Its problem is titled **Start the old application**, and it says what CodeLead tried and the way out. Start the application by hand, or fix the profile, then run `codelead modernize run read`.

With no profile, the stage waits in the same way when nothing answers at an `http` address of this machine. An address on another machine, or an `https` one, is crawled as you gave it.

When the address already answers before the stage, CodeLead uses the application as it is, and never stops it.

## The other steps that use it

- **The recordings.** In the old application's folder, [`codelead analyst record --base <URL>`](../analyst/reference/analyst-record.md) starts the application before the recorder opens, and stops it when the recorder ends.
- **The proof of the journeys.** The step that sets up the rebuild, and [`codelead rebuild journeys --prove`](../cli/codelead-rebuild-journeys.md), start it for the walk and stop it after.

Each of them stops the application only when it started it. When you press Ctrl+C, or when the command is asked to end, the application is stopped too. When the application does not answer and CodeLead may not start it, each says the same way out and does nothing.

The recorder and `codelead rebuild journeys --prove` work on whatever answers at the address, also when it answers an error page. One line says what answered, and who started it. When nothing answers and CodeLead cannot or may not start the application, they wait for you to start it.

The address must be the profile's own. When nothing answers at the program's address and the profile serves another one, the problem names both. Record the profile for the program's address. Or record it again with `--use-address`: the program then reads the profile's address.

## Restore a disposable copy before each journey

A fresh browser starts with no cookies. It can still see rows an earlier journey changed on the server. If you have a command that restores a **disposable local copy** while the application runs, add a `reset` entry inside `modernization.source` in the old application's `.codelead/config.json`. For example, if your script lives in `tools`, the value of `reset` could be

```json
{
  "command": "node",
  "args": ["restore-copy.cjs"],
  "cwd": "tools"
}
```

Use one executable and separate arguments. The optional `cwd` is a folder inside the old application, relative to its root. Keep secrets out of the command. CodeLead displays it for approval.

1. Confirm that the application uses a copy of the data you can lose. Check that the restore command works while the application is running.
2. Run [the proof](../cli/codelead-rebuild-journeys.md#with---prove-the-journeys-walked-on-the-old-application) at the profile's own local address. The setup stage can ask the same question.
3. Check the executable, arguments, folder and address. Choose Yes only if you can discard changes to that copy. The command runs before every journey, including the first one. A failure stops the walk and leaves any earlier proof file in place. Check the command, restore the copy and try again.

For example, the question for a local copy could look like this.

> Run ["node","restore-copy.cjs"] in "/work/old/tools" before each journey at http://localhost:5080? Only approve a copy of the data that you can lose. Each reset discards changes. It gets the system's own variables only.

The reset runs in the resolved folder you approved. If a link points elsewhere after approval, the proof stops. The reset gets the system's own variables only, such as `PATH`, `HOME`, `TEMP`, `USERPROFILE`, `PROGRAMFILES` and `DOTNET_ROOT`. Set anything else it needs inside the script. It gets no variable from a `.env` file, no key, and nothing from the profile's own `env`.

When a reset fails, the words say how: it could not start, it exited with a code, or it was stopped after 120 seconds. CodeLead never shows or stores what the command printed, because that can hold a password. Run the command yourself to read it.

When you record the run profile again, CodeLead keeps the reset and says so. A reset that is not valid is left out, and one line says that too.

At the same address, the proof can also ask to [register throw-away accounts](../cli/codelead-rebuild-journeys.md#when-a-journey-needs-a-signed-in-user), for journeys that need a signed-in user. That is a question of its own, after this one.

Permission to start the application covers startup alone. An unattended proof, a different address (even `localhost` instead of `127.0.0.1`) or a No leaves the reset off. When the settings file cannot be read, CodeLead says that it does not know whether a reset is set. Correct the file first. An invalid reset prevents CodeLead from starting the application from that profile. Check it with `codelead modernize source --show`. Without a reset, restore the copy yourself before the proof. Independent reads run first. Failures after a request that can write wait for proof on clean data. The last journey can leave changes in the copy even with resets enabled.

## Take the profile out

```console
codelead modernize source --clear
```

```output
The run profile is taken out of .codelead/config.json: the program starts nothing; the read stage's Explorer crawls the address the state file names (codelead modernize start without --base names none).
```

## Details

- **Where**: `modernization.source` in the old application's `.codelead/config.json`.
- **What CodeLead does with the process**: it starts the application in its own process group, and records it in `.codelead/acceptance/servers.json`. The application's output goes to `.codelead/acceptance/servers/source.log`. It stops it when the Explorer is done, and again at the end of the stage, whatever happened.
- **Stop**: `codelead modernize stop` stops a running stage, and the application that CodeLead started for it, within half a second.
- **A profile with a problem** is refused as a whole, with every problem in words. A bad profile never breaks other commands.

## See also

- [`codelead modernize source`](../cli/codelead-modernize-source.md)
- [`/modernize --source`](../chat-commands/modernize.md#--source)
- [Run profile](../reference/run-profile.md)
- [The dossier](dossier.md): the Read stage and the Explorer
- [Explore an application](../analyst/explore-an-application.md)
- [Build .NET Framework projects on Windows](../how-to/build-on-windows.md)
