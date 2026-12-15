# Getting started

Install one NuGet package, choose a connection string, and the database file is created the first time you open it.

## Install

```bash
dotnet add package Microsoft.Data.Sqlite
```

The package bundles the native SQLite library for Windows, Linux, macOS, Android and iOS, so the target machine needs nothing else installed. It supports current .NET and, through .NET Standard 2.0, .NET Framework.

Other options exist: `System.Data.SQLite` is a long-standing third-party provider, and `sqlite-net` is a lightweight ORM. This wiki uses `Microsoft.Data.Sqlite` because it is the provider that EF Core builds on.

## Connection strings

| Keyword | Values | Purpose |
| --- | --- | --- |
| Data Source | File path, or `:memory:` | Location of the database file |
| Mode | ReadWriteCreate (default), ReadWrite, ReadOnly, Memory | How the file is opened; ReadWriteCreate creates it if missing |
| Cache | Default, Private, Shared | Shared cache across connections in one process |
| Foreign Keys | True or False | Enforce foreign key constraints; set it explicitly |
| Pooling | True (default) or False | Reuse underlying connections |
| Default Timeout | Seconds, default 30 | Command timeout; also how long a command waits on a locked database |
| Password | Text | Encryption key; works only with an encryption-enabled build such as SQLCipher |

Build connection strings with the builder rather than concatenating text, which handles quoting of paths with spaces or semicolons:

```csharp
var builder = new SqliteConnectionStringBuilder
{
    DataSource = "data/app.db",
    Mode = SqliteOpenMode.ReadWriteCreate,
    Cache = SqliteCacheMode.Default,
    ForeignKeys = true
};

using var connection = new SqliteConnection(builder.ToString());
connection.Open();
```

## Open connections freely

A SQLite connection opens a local file, so it is cheap. Open a connection for each unit of work, wrap it in `using`, and let pooling reuse the underlying handle. Do not share one connection across threads.

```csharp
using var connection = new SqliteConnection(connectionString);
connection.Open();

using var command = connection.CreateCommand();
command.CommandText = "SELECT sqlite_version()";
Console.WriteLine(command.ExecuteScalar());   // for example 3.46.0
```

## Choose where the file lives

- Desktop apps: `Environment.SpecialFolder.LocalApplicationData` for per-user data, `CommonApplicationData` for data shared by all users on the machine.
- .NET MAUI and mobile: `FileSystem.AppDataDirectory`, which is private to the app and included in device backups.
- Services and containers: a directory on a mounted volume, so the file survives restarts and redeploys.
- Tests: `:memory:` or a file under `Path.GetTempPath()`.

Avoid network shares and synced folders such as OneDrive or Dropbox for a database that is in use. SQLite relies on file locking that those file systems do not provide reliably.
