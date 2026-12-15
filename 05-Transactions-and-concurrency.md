# Transactions and concurrency

SQLite allows many simultaneous readers but only one writer at a time. Short transactions, WAL mode and a single write path keep that limit invisible for most applications.

## Explicit transactions

Every change is atomic. Wrapping related statements in one transaction makes them succeed or fail together, and is also much faster than committing each statement separately.

```csharp
using var connection = new SqliteConnection(connectionString);
connection.Open();

using var transaction = connection.BeginTransaction();

using var debit = connection.CreateCommand();
debit.Transaction = transaction;
debit.CommandText = "UPDATE accounts SET balance = balance - $amount WHERE id = $id";
debit.Parameters.AddWithValue("$amount", 100);
debit.Parameters.AddWithValue("$id", 1);
debit.ExecuteNonQuery();

using var credit = connection.CreateCommand();
credit.Transaction = transaction;
credit.CommandText = "UPDATE accounts SET balance = balance + $amount WHERE id = $id";
credit.Parameters.AddWithValue("$amount", 100);
credit.Parameters.AddWithValue("$id", 2);
credit.ExecuteNonQuery();

transaction.Commit();   // disposing without Commit rolls everything back
```

## Write-ahead logging (WAL)

WAL mode lets readers continue while a write is in progress, and is the recommended mode for applications with concurrent access. The setting is stored in the database file, so it only needs to be set once.

```csharp
using var command = connection.CreateCommand();
command.CommandText = "PRAGMA journal_mode = WAL;";
command.ExecuteNonQuery();
```

| | Rollback journal (default) | WAL |
| --- | --- | --- |
| Readers during a write | Blocked at commit | Not blocked |
| Writer during reads | Waits for readers to finish | Not blocked |
| Writers at once | One | One |
| Files on disk | `app.db`, temporary `-journal` | `app.db`, `-wal`, `-shm` |
| Network file systems | Works poorly | Not supported |

## Waiting for locks

When another connection holds the write lock, SQLite waits up to the connection's timeout, then fails with a `SqliteException` carrying error code 5 (SQLITE_BUSY). Raise the wait in the connection string, and keep write transactions short.

```csharp
var connectionString = "Data Source=app.db;Default Timeout=30";

try
{
    // write work
}
catch (SqliteException ex) when (ex.SqliteErrorCode == 5)
{
    // another writer held the lock for longer than the timeout
}
```

## One write path

For write-heavy code, send all writes through a single gate so writers queue in your process instead of competing for the file lock:

```csharp
public sealed class SerializedWriter(string connectionString)
{
    private readonly SemaphoreSlim _gate = new(1, 1);

    public async Task WriteAsync(Action<SqliteConnection, SqliteTransaction> work)
    {
        await _gate.WaitAsync();
        try
        {
            await Task.Run(() =>
            {
                using var connection = new SqliteConnection(connectionString);
                connection.Open();
                using var transaction = connection.BeginTransaction();
                work(connection, transaction);
                transaction.Commit();
            });
        }
        finally
        {
            _gate.Release();
        }
    }
}
```

## Threads and processes

- `SqliteConnection`, commands and readers are not thread-safe. Use one connection per operation or per thread.
- Connection pooling is on by default, so opening a connection per operation is inexpensive.
- Several processes can use the same file on a local disk. The operating system's file locks keep them consistent.
- Do not place a database that is in use on a network share. Locking there is unreliable and can corrupt the file.
