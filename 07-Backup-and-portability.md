# Backup and portability

A SQLite backup is a copy of one file, and restoring is copying it back. The only care needed is to copy a consistent snapshot while the database may be in use.

## Online backup with the backup API

`BackupDatabase` copies a consistent snapshot into another database while other connections keep reading and writing the source. It is the safest default.

```csharp
using var source = new SqliteConnection("Data Source=app.db");
source.Open();

var backupPath = $"backups/app-{DateTime.UtcNow:yyyyMMdd-HHmmss}.db";
Directory.CreateDirectory("backups");

using var destination = new SqliteConnection($"Data Source={backupPath}");
source.BackupDatabase(destination);
```

## Compact copy with VACUUM INTO

`VACUUM INTO` writes a defragmented, minimal-size copy of the database. The target file must not already exist.

```csharp
using var command = connection.CreateCommand();
command.CommandText = "VACUUM INTO $path";
command.Parameters.AddWithValue("$path", "backups/compact.db");
command.ExecuteNonQuery();
```

## Copying the file directly

A plain `File.Copy` is safe only when nothing is writing. In WAL mode, committed data can sit in the `-wal` file until a checkpoint moves it into the main file. Before copying, close every connection, or force a checkpoint first:

```csharp
using var command = connection.CreateCommand();
command.CommandText = "PRAGMA wal_checkpoint(TRUNCATE);";
command.ExecuteNonQuery();
```

## Restore

1. Close all connections and call `SqliteConnection.ClearAllPools()` so no file handles remain.
2. Delete any leftover `app.db-wal` and `app.db-shm` files next to the old database.
3. Copy the backup over `app.db`.
4. Open a connection and run `PRAGMA integrity_check`.

```csharp
using var command = connection.CreateCommand();
command.CommandText = "PRAGMA integrity_check";
var result = (string)command.ExecuteScalar()!;   // "ok" when the file is healthy
```

## Portability

- The same `.db` file opens unchanged on Windows, Linux, macOS, Android and iOS, regardless of 32-bit or 64-bit and byte order.
- The file format is documented and kept backward compatible, so a file written today stays readable by future SQLite versions.
- Export to plain SQL text or CSV with the `sqlite3` shell when you need a format that outlives any one tool:

```bash
sqlite3 app.db ".dump" > app.sql
sqlite3 -header -csv app.db "SELECT * FROM notes" > notes.csv
```

## Encryption

Standard SQLite files are not encrypted. Three common options:

- Operating-system disk encryption such as BitLocker, FileVault or LUKS, which protects the file at rest with no code changes.
- SQLCipher, an encrypted build of SQLite. Swap the default native library for the SQLCipher bundle and supply a key in the connection string. Check the license terms of the build you choose.
- Encrypting individual sensitive columns in your own code before storing them.

```bash
dotnet add package Microsoft.Data.Sqlite.Core
dotnet add package SQLitePCLRaw.bundle_e_sqlcipher
```

```csharp
var connectionString = new SqliteConnectionStringBuilder
{
    DataSource = "secure.db",
    Password = keyFromSecureStore   // never hard-code the key
}.ToString();
```
