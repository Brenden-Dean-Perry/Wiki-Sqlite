# SQLite wiki for C# developers

## What SQLite is

SQLite is a complete SQL database engine that runs inside your application process and stores everything (tables, indexes, triggers, views) in one ordinary file. There is no server to install, configure or secure: your C# code opens a file path and starts running queries.

It is the most widely deployed database in the world, built into every phone, browser and major operating system, and it is public domain, so it can be used in commercial products with no license fees.

This wiki documents SQLite for .NET developers. Every example uses C# with the `Microsoft.Data.Sqlite` ADO.NET provider, and each page leads with the practical point before the detail.

### Wiki pages

| Page | What it covers |
| --- | --- |
| 01-Standalone-file-benefits | Why a single-file, serverless database simplifies development, deployment and backup |
| 02-Getting-started | Installing the package, connection strings, creating a database |
| 03-Queries-and-CRUD | Parameters, reading rows, inserting, updating, deleting |
| 04-Schema-and-data-types | Type affinity, constraints, foreign keys, migrations |
| 05-Transactions-and-concurrency | Transactions, WAL mode, busy timeouts, thread safety |
| 06-Performance | Indexes, PRAGMA settings, bulk inserts, query plans |
| 07-Backup-and-portability | Copying, the online backup API, VACUUM INTO, encryption options |
| 08-Dapper-and-EF-Core | Higher-level data access on top of SQLite |
| 09-Limitations-and-when-to-choose-something-else | Where SQLite stops being the right tool |

## Why a standalone database file matters

A SQLite database is one file you can copy, email, check into a repository or attach to a bug report. That single property drives most of its advantages over client-server databases such as SQL Server or PostgreSQL.

| Benefit | What it means in practice |
| --- | --- |
| Zero configuration | No server install, no ports, no users or logins to manage. Opening the file creates the database. |
| Serverless | The engine is a library in your process. Queries are function calls, not network round trips, so latency is microseconds. |
| One portable file | The same `.db` file works on Windows, Linux, macOS, Android and iOS, on 32-bit and 64-bit, and across CPU architectures. |
| Trivial deployment | Ship the file with your app or create it on first run. No installer step, no connection string secrets. |
| Simple backup | Copy the file (safely, see Backup and portability). Restoring is copying it back. |
| Easy testing | Each test can use a fresh in-memory database or a temp file, and discard it afterwards. |
| Reproducible bugs | A customer sends the file and you open the exact data they have. |
| Long-term stability | The file format is a documented, stable format that the library has promised to keep readable through at least 2050. |
| Reliable | Transactions are ACID, even across power loss and crashes. |
| Free | Public domain, no license cost or per-core fees. |

### Where the standalone model fits best

- Desktop, mobile and CLI applications that need local structured storage.
- Application file formats: the `.db` file is the document, in place of a zip of XML or JSON.
- Caches, queues and local state for services and background workers.
- Embedded and IoT devices.
- Data exchange: a single file that carries schema and data together, and can be queried with any SQLite tool.
- Development and automated tests, standing in for a heavier database.
- Small to medium websites and internal tools with moderate write traffic.

### Contrast with a server database

| | SQLite | Client-server database |
| --- | --- | --- |
| Install | NuGet package only | Separate server install and upkeep |
| Connection | File path | Host, port, credentials, network |
| Access control | File system permissions | Database logins and roles |
| Concurrent writers | One at a time (many readers) | Many |
| Scale-out | Single machine | Replicas, clustering |
| Best for | Local, embedded, single-node data | Shared multi-user, multi-server data |

The last two rows are the trade-off: SQLite gives up multi-writer concurrency and network access in exchange for simplicity. The Limitations page covers where that line sits.

## Quick start

A working SQLite database in C# takes one NuGet package and about fifteen lines.

```bash
dotnet add package Microsoft.Data.Sqlite
```

```csharp
using Microsoft.Data.Sqlite;

using var connection = new SqliteConnection("Data Source=app.db");
connection.Open();   // creates app.db if it does not exist

using (var create = connection.CreateCommand())
{
    create.CommandText = """
        CREATE TABLE IF NOT EXISTS notes (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            created TEXT NOT NULL DEFAULT (datetime('now'))
        )
        """;
    create.ExecuteNonQuery();
}

using (var insert = connection.CreateCommand())
{
    insert.CommandText = "INSERT INTO notes (title) VALUES ($title)";
    insert.Parameters.AddWithValue("$title", "Hello SQLite");
    insert.ExecuteNonQuery();
}

using (var select = connection.CreateCommand())
{
    select.CommandText = "SELECT id, title, created FROM notes";
    using var reader = select.ExecuteReader();
    while (reader.Read())
        Console.WriteLine($"{reader.GetInt64(0)}: {reader.GetString(1)} ({reader.GetString(2)})");
}
```

After running this, `app.db` sits next to your executable. Copy it anywhere and open it with the same code, or with the `sqlite3` command-line tool or a viewer such as DB Browser for SQLite.

Next: Getting started covers connection strings, in-memory databases and file locations in detail.
