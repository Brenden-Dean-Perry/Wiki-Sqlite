# Limitations and when to choose something else

SQLite trades multi-user server features for simplicity. It is the right choice when one machine owns the data, and the wrong one when many machines must write to it at once.

## Known limitations

| Limitation | Detail | Workaround |
| --- | --- | --- |
| One writer at a time | Only one write transaction runs per database file, though readers continue in WAL mode | Short transactions, WAL, a single write path, or split data into several files |
| No network server | The engine runs inside your process, so other machines cannot connect to it | Put an API in front of it, or use a server database |
| Network file systems | File locking on network shares is unreliable and risks corruption | Keep the file on a local disk |
| No user accounts | Access control is file permissions only | OS permissions, disk encryption, SQLCipher |
| Limited `ALTER TABLE` | Type and constraint changes need a table rebuild | Create new table, copy rows, drop old, rename |
| No stored procedures | Business logic lives in your application | C# code, or user-defined functions below |
| Dynamic typing | A column accepts values of any type unless the table is `STRICT` | Use `STRICT` tables and `CHECK` constraints |
| Size ceilings | A database can reach about 281 TB, and a single value is limited to 1 GB by default | Rarely a practical limit; store very large files outside the database |

## Extend SQL with C# functions

Without stored procedures, you can still call your own .NET code from SQL by registering a function on the connection:

```csharp
using var connection = new SqliteConnection(connectionString);
connection.Open();

connection.CreateFunction(
    "regexp",
    (string pattern, string input) => System.Text.RegularExpressions.Regex.IsMatch(input, pattern));

using var command = connection.CreateCommand();
command.CommandText = "SELECT title FROM notes WHERE title REGEXP $pattern";
command.Parameters.AddWithValue("$pattern", "^Hello");
using var reader = command.ExecuteReader();
```

Functions are registered per connection, so register them each time you open one.

## Choose SQLite when

- The data belongs to one application or one machine: desktop, mobile, CLI, device or single-node service.
- You want zero setup and a file you can copy, inspect and attach to a bug report.
- Reads far outnumber writes, or writes come from one process.
- You need a fast, isolated database for tests and development.
- The file itself is the product: an export, a document format, a shipped dataset.

## Choose a server database when

- Many users or services write to the same data at the same time from different machines.
- You need fine-grained roles, row-level security or built-in auditing.
- The data must scale beyond one machine through replication or clustering.
- You depend on stored procedures, rich concurrent write throughput or server-side jobs.

A common pattern is both: a server database as the shared source of truth, and SQLite as the local cache or offline store on each client.
