---
title: codelead rebuild recorded-seed
description: Copy a local sample of the recording database to an existing rebuild for journey resets.
kind: reference
area: cli
date: 2026-12-17
---

# codelead rebuild recorded-seed

**Applies to:** CodeLead 0.1 and later

## Name

`codelead rebuild recorded-seed` copies recorded rows to the rebuild's local sample database seed.

## Synopsis

```console
codelead rebuild recorded-seed [--target <repo>] [--connection <name> | --server <instance> --database <name>] [--yes]
```

## Description

Use this command on Windows after you have made a rebuild with a generated sample seed. Open the recording database in its local SQL Server or LocalDB instance. The command uses Windows PowerShell and the .NET SQL client to read it.

Check the server and database shown in the terminal. Type `yes` to read the rows. Each table contributes at most 50 rows. Child rows are selected from those whose parents were kept. The command prints the counts left out. The original ids and dates are preserved.

The command leaves recorded users, role memberships, logins, claims and tokens in the recording database. It lists excluded tables and row counts. If the model cannot identify the identity tables, the command says so and checks table names and credential columns before reading rows. For a mapped Identity store, every reset leaves those tables empty. The walk creates its disposable account through registration.

The rows go into `SampleSeed/seed.local.sql`, which Git ignores. A second ignored file, `SampleSeed/copied.local.json`, names them for the walk. The next walk restores them before each journey. CodeLead checks previously accepted parts on the new sample.

The recorded rows are for the walk only. The rebuild's own tests keep the generated `seed.sql`, because they were written on its rows and must pass on any machine. So the committed note `copied.json` and `seed.sql` stay as they are. For example, a test that expects "Client 1" still finds it, while the walk clicks the recorded client's name.

## Options

- `--target <repo>` selects the existing rebuild. The default is the current folder.
- `--connection <name>` selects the named entry in the old web application's configuration. Use this when the command lists several choices.
- `--server <instance>` and `--database <name>` select a mounted database on a local SQL Server or LocalDB instance. Use the pair when the recording has moved. The command connects with your Windows account and leaves the old application’s configuration alone.
- `--yes` gives consent when running unattended. The command prints the selected database and server before reading. Without a terminal or this option, it keeps the existing seed.
- `-h, --help` shows the command's options.

## Exit status

| Code | Meaning | Next step |
| --- | --- | --- |
| 0 | The seed was installed or consent was declined. | Read the final message for the outcome. |
| 1 | CodeLead could not prepare the seed. | Follow the reported check and retry. |
| 2 | The local SQL Server instance could not be opened. | Start it under the Windows user who owns it. |
| 3 | The instance has not mounted the database file. | Start the old application once to attach the file, then retry. |
| 4 | The database found does not match the selected configuration. | Verify the selected connection and local instance. |
| 5 | Windows PowerShell is unavailable. | Run the command on Windows with PowerShell installed. |
| 6 | Windows PowerShell could not set up the SQL client, before any database was opened. | Report the sentence with your Windows PowerShell version. |
| 7 | The database was opened, and reading from it failed. | Check that your account may read the tables, then retry. |

## Examples

Run this in the rebuild folder if the recording used a connection named `Store`:

```console
codelead rebuild recorded-seed --connection Store
```

For a recording moved to another local instance:

```powershell
codelead rebuild recorded-seed --server '(localdb)\MSSQLLocalDB' --database 'Store Recording'
```

## See also

- [The rebuild's sample database](../modernization/rebuild.md#the-day-reset-and-the-api-one-contract).
