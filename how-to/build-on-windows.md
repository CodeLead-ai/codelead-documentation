---
title: Build .NET Framework projects on Windows
description: Set up a Windows machine so that CodeLead can build and test an old .NET Framework project, and check what CodeLead found.
kind: how-to
area: how-to
date: 2026-11-20
---

# Build .NET Framework projects on Windows

This guide sets up a Windows machine so that CodeLead can build an old .NET Framework project, such as the Basic Store sample's `webapp`. CodeLead builds such a project with Visual Studio's MSBuild, and runs its tests with `dotnet test`. It finds MSBuild by itself once it is installed.

**In short**
- You know why `dotnet build` cannot build an old web project, and what CodeLead uses in its place.
- You install the Build Tools with the web workload, or Visual Studio with the web workload.
- You check what CodeLead found with `codelead doctor`, and you can declare your own build commands.

## Before you begin

- A Windows machine. Visual Studio's MSBuild runs on Windows only. On macOS or Linux, CodeLead refuses the pins and the transforms of such a project before any model call.
- [CodeLead installed](../get-started/install.md), with the .NET SDK. `dotnet test` runs the tests.
- The project's own .NET Framework version, for example 4.5. Read it in the dossier's `modernization-readiness.md`, or in the project file's `TargetFrameworkVersion`.

## Why dotnet build cannot build an old web project

An old-style web project imports Visual Studio's web targets: `$(VSToolsPath)\WebApplications\Microsoft.WebApplication.targets`. The .NET SDK resolves that path into its own folder, where the file does not exist. So `dotnet build` fails before it compiles anything, with MSB4019:

```output
WebApplication1\webapp.csproj(327,3): error MSB4019: The imported project "C:\Program Files\dotnet\sdk\11.0.100\Microsoft\VisualStudio\v18.0\WebApplications\Microsoft.WebApplication.targets" was not found.
```

The same happens to any project that references such a project, for example the pins' test project. CodeLead reads this from the project files themselves: the old format, the imports that only Visual Studio carries, and the project type. It never guesses from a project's name.

## Install the build tools

Install one of these:

- **Visual Studio** 2022 or later, any edition, with the workload **ASP.NET and web development**. Use this on a developer's machine. It also installs IIS Express, which runs the old application.
- **Build Tools for Visual Studio**, with the workload **Web development build tools**. Its id is `Microsoft.VisualStudio.Workload.WebBuildTools`. Use this on a build machine, where nobody opens the code.

### Get the targeting pack of the project's version

An old project needs the **reference assemblies** of its .NET Framework version, also called the **targeting pack**. Each version has its own. A current Visual Studio leaves old versions out, such as 4.5. So a new machine can have Visual Studio, and still not build the project.

Run `codelead doctor` in the project's folder. It names the version that the projects need, and says whether the pack is there. When it is missing, get it in one of two ways:

- **With an installer.** In the Visual Studio Installer, look under **Individual components** for the version's targeting pack. Or install the Developer Pack from [Microsoft's page](https://aka.ms/msbuild/developerpacks).
- **From a NuGet package**, when the installers do not offer the version. For 4.5:

  <!-- described, not captured -->
  1. Download the package `Microsoft.NETFramework.ReferenceAssemblies.net45` from nuget.org.
  2. Open the `.nupkg` file as a zip file.
  3. As an administrator, copy its folder `build\.NETFramework\v4.5` to `C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5`.

Then run `codelead doctor` again. When CodeLead finds the pack, the row reads:

<!-- described, not captured -->
```output
ok       Reference assemblies, .NET Framework 4.5 (targeting pack)  found in C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5; needed by webapp
```

> [!NOTE]
> The steps and the outputs about the targeting pack, the packages and the database files come from CodeLead's code and tests. They were not captured on a Windows machine.

CodeLead also says it before the gate builds the project, and before it asks a model for the pins. It never stops for it: the build decides. When the build fails with `MSB3644`, the result says `The .NET Framework 4.5 targeting pack is not on this machine`, and no repair runs.

### When CodeLead blames the machine, and when the code

CodeLead blames the machine only for what your **last commit** already asked for. It reads all the old projects of the build together. For anything else, the failure is the code's. Then a repair can run, and a note says what to look at first.

- **A targeting pack.** A project asked for 4.5 in the last commit: the machine lacks the pack. The project file changed from 4.5 to 4.8.1 since then: the code comes first.
- **A package.** The last commit already had it, at that version: the machine lacks it. It was added or changed since then: the code comes first.
- **Some of each.** The machine is blamed, and the words also name the new packages. When the package source does not have a new package, the code comes first.

Sometimes a build only says that a type was not found, while packages are missing and their restore failed. When your last commit had all of them, CodeLead asks you to put the restore right first. If the build still fails after that, CodeLead looks at the code.

Other changes to the project file do not count. For example, an old project file lists every source file, so a new source file changes it. That says nothing about the machine.

A **half-done upgrade** is always the code's. For example, the project file reads EntityFramework 6.5.0, and `packages.config` still lists 6.4.4. No restore can bring 6.5.0. The note says:

<!-- described, not captured -->
```output
Note: webapp.csproj reads EntityFramework 6.5.0 and packages.config lists EntityFramework 6.4.4: they must agree.
```

A **changed path** is the code's too. For example, the project file reads `build\net48\x.props` from a package that is on the machine and has only `build\net45`. When your last commit already had the path, the package on the machine is not whole. Then delete its folder first, and run the check again. A restore alone skips a folder that is there.

CodeLead cannot compare a version that only a `Directory.Build.props` file sets. It then blames the machine. Without a git repository, it has no last commit to compare with. Then it blames the machine too, except for a half-done upgrade, which needs no comparison.

### The packages of an old project

An old project lists its NuGet packages in a `packages.config` file. They are often not in git. MSBuild's `-restore` alone does not restore them. So CodeLead looks first. When a package that the project reads is not there, CodeLead restores it before the build:

<!-- described, not captured -->
```output
webapp keeps its packages in a packages.config, and 23 packages it reads are not in the folder packages: restoring them before the build.
```

This needs MSBuild 16.5 or later (Visual Studio 2019 or later), and a network that reaches the package source. When the restore fails, the build still runs. If the build then fails for the packages, the result says why the restore failed and what to run:

<!-- described, not captured -->
```output
Next:
  - Put right what stopped the restore (most often the network, a proxy, or the sign-in of a private package source). CodeLead tries the restore again by itself at the next check after 10 minutes. Restoring by hand works at once
  - Or restore them yourself: build the solution once in Visual Studio. Or, in the folder that holds WebApplication1, run: nuget restore "WebApplication1/webapp.csproj" -PackagesDirectory "packages"
```

When the package source does not have a package, the result names the package instead. A restore that failed is not repeated for 10 minutes. When the package source did not answer, the other projects wait those 10 minutes too. When a project's own restore failed and its `packages.config` changes, CodeLead tries that project again at once. A project that only waits for the source still waits. CodeLead writes no packages outside the repository.

A command that you declare yourself gets the same restore when its arguments hold `-restore`.

### Database files from another machine

A database file (`.mdf`) remembers the version of the SQL Server or LocalDB that wrote it. An older LocalDB cannot open a newer file. This happens when you copy an application from one machine to another. CodeLead then says `The database files are newer than the SQL Server or LocalDB of this machine`. The files are not damaged. You have two ways:

- Install the same LocalDB version as on the first machine, or a newer one. An instance that is already on the machine keeps its old version, so create it again after the install. `SqlLocalDB info MSSQLLocalDB` shows the version of an instance.
- Or use database files made on this machine. A backup made by the newer version does not open here either.

## Check what CodeLead found

Run [`codelead doctor`](../cli/codelead-doctor.md). It lists MSBuild beside the .NET SDK. When CodeLead finds MSBuild, the row is `ok`, with the path and how it was found:

<!-- described, not captured -->
```output
ok       .NET SDK (for .NET projects)                          SDK 10.0.302
ok       MSBuild (Visual Studio, for .NET Framework projects)  found at <Visual Studio folder>\MSBuild\Current\Bin\MSBuild.exe (vswhere)
```

When it does not find MSBuild, the row says so. On Windows, the fix names the workload to install, and the places that CodeLead looked. On a Mac, the row reads:

```output
missing  MSBuild (Visual Studio, for .NET Framework projects)  not found: needed only for non-SDK .NET Framework projects  → Visual Studio's MSBuild runs on Windows only; a non-SDK .NET Framework project is built there (or declare its commands in .codelead/validation.json).
```

The row is not required: a folder with no .NET Framework project does not need MSBuild.

In a folder with old projects, one more row names the targeting pack that they need. On a new Windows machine, it can read:

<!-- described, not captured -->
```output
missing  Reference assemblies, .NET Framework 4.5 (targeting pack)  not in C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.5; needed by webapp  → Install the .NET Framework 4.5 targeting pack: …
```

On a Mac, the row is `skip`, with `not checked here: they are looked for on Windows only`.

### Where CodeLead looks

On Windows, CodeLead looks in this order, and keeps the first MSBuild that it finds:

1. **vswhere**, the tool that the Visual Studio installer puts in `%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\`. CodeLead asks it for the latest instance that has MSBuild: `vswhere -latest -products * -requires Microsoft.Component.MSBuild -find MSBuild\**\Bin\MSBuild.exe`. This finds every edition and the Build Tools.
2. **`MSBuild.exe` on the PATH**, as in a Developer Command Prompt.
3. **The Visual Studio folders**: 2026 (folder `18`), 2022, 2019 and 2017, in each edition: Enterprise, Professional, Community, BuildTools, Preview and Insiders.

On another system, CodeLead looks only for Mono's `msbuild` on the PATH.

## See what the gate runs

For a project of this class, [the gate](../concepts/validation-and-the-gate.md) runs two commands in place of `dotnet build`:

```text
<MSBuild.exe> <the project or the solution> -restore -nologo -v:minimal
dotnet test <the test project> --no-build -nologo
```

The scope's row in the validation says why. In CodeLead's tests, on a copy of the Basic Store sample's project, it reads:

```output
MSBuild (Visual Studio): the project references a .NET Framework web project that the .NET SDK cannot build (webapp: non-SDK, v4.5, web application project type)
```

A test project in the old format cannot run under `dotnet test`. The row then says that its tests are not run, and names the runner to declare: `vstest.console.exe`.

### What CodeLead does about MSB4019

CodeLead recovers before it asks you:

- **MSBuild found**: a `dotnet build` or `dotnet test` that fails with MSB4019 on Visual Studio's targets is run once more with MSBuild. The output says so: `dotnet build could not evaluate Legacy.Web\Legacy.Web.csproj (MSB4019); building with Visual Studio's MSBuild instead.`
- **MSBuild not found**: the gate does not run `dotnet build`, because it could only fail. It stops with `Visual Studio's MSBuild is needed and was not found`, what it looked for, and the ways out.

The pins have one more way out. Sometimes MSBuild is missing, but a Windows build left the project's assembly in its `bin` folder. Then the pins reference that assembly in place of the project.

See [Messages and what to do](../reference/messages.md) for each message.

## Declare your own commands

When CodeLead's choice does not fit, declare the commands yourself in `.codelead/validation.json`. A declared scope replaces what CodeLead detects. A bare `msbuild` command is found the same way as above, so the file works on any Windows machine. For example, to build the Basic Store sample's solution first:

```json
{
  "schema": "codelead.validation/1",
  "scopes": {
    ".": [
      {
        "label": "build sampleapp.slnx (MSBuild)",
        "command": "msbuild",
        "args": ["sampleapp.slnx", "-restore", "-nologo", "-v:minimal"]
      }
    ]
  }
}
```

Keep the entries that the pins added to this file. See [Declare validation commands](declare-validation-commands.md) and [Validation file](../reference/validation-file.md).

## Check that it worked

1. Run `codelead doctor` in the project's folder. The MSBuild row and the reference assemblies' row are `ok`.
2. In the chat of the old application, run [`/validate`](../chat-commands/validate.md). The scope's row names MSBuild, and its build passes.
3. Run the pins: [`/modernize --pin webapp`](../chat-commands/modernize.md#--pin). They no longer stop with `The pins of webapp need Visual Studio's MSBuild, and it is not on this machine.`

## See also

- [Pins](../modernization/pins.md)
- [Transforms](../modernization/transforms.md)
- [`codelead doctor`](../cli/codelead-doctor.md)
- [Declare validation commands](declare-validation-commands.md)
- [Validation and the gate](../concepts/validation-and-the-gate.md)
- [Start the old application for CodeLead](../modernization/source-run-profile.md)
- [Tutorial: modernize a .NET Framework application](../tutorials/modernize-a-dotnet-framework-app.md)
