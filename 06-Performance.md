# Performance

SQLite has no network hop, so queries are fast by default. Most slowness traces to many tiny transactions, missing indexes or default PRAGMA settings.

## Bulk insert in one transaction

In autocommit mode, each statement is its own transaction and waits for the disk. One transaction around the whole batch pays that cost once. Reuse a single command and parameters rather than creating them per row.

```csharp
using var transaction = connection.BeginTransaction();

using var command = connection.CreateCommand();
command.Transaction = transaction;
command.CommandText = """
    INSERT INTO readings (sensor_id, value, taken)
    VALUES ($sensor, $value, $taken)
    """;

var sensor = command.Parameters.Add("$sensor", SqliteType.Integer);
var value = command.Parameters.Add("$value", SqliteType.Real);
var taken = command.Parameters.Add("$taken", SqliteType.Text);

foreach (var reading in readings)
{
    sensor.Value = reading.SensorId;
    value.Value = reading.Value;
    taken.Value = reading.Taken.ToString("O");
    command.ExecuteNonQuery();
}

transaction.Commit();
```

## Indexes

An index turns a full table scan into a lookup. Index the columns used in `WHERE`, `JOIN` and `ORDER BY`, and put equality columns first in a multi-column index.

```sql
CREATE INDEX ix_readings_sensor_taken ON readings (sensor_id, taken);
```

Check that a query uses the index with `EXPLAIN QUERY PLAN`. A line starting with `SCAN` means a full scan; `SEARCH ... USING INDEX` means the index is used.

```csharp
using var command = connection.CreateCommand();
command.CommandText = """
    EXPLAIN QUERY PLAN
    SELECT value FROM readings WHERE sensor_id = $sensor AND taken > $since
    """;
command.Parameters.AddWithValue("$sensor", 7);
command.Parameters.AddWithValue("$since", "2026-01-01");

using var reader = command.ExecuteReader();
while (reader.Read())
    Console.WriteLine(reader.GetString(3));   // the plan detail column
```

## PRAGMA settings

| PRAGMA | Suggested value | Effect |
| --- | --- | --- |
| `journal_mode` | `WAL` | Concurrent readers and writer; persists in the file |
| `synchronous` | `NORMAL` (with WAL) | Fewer disk syncs per commit; a power loss can drop the last transactions but cannot corrupt the file |
| `cache_size` | `-64000` | Negative values are KiB, so this is a 64 MB page cache per connection |
| `temp_store` | `MEMORY` | Keep temporary tables and sort files in RAM |
| `mmap_size` | `268435456` | Memory-map up to 256 MB of the file for faster reads |
| `foreign_keys` | `ON` | Enforce relationships; also set in the connection string |

Except `journal_mode`, these apply per connection, so run them each time a connection opens:

```csharp
static SqliteConnection OpenTuned(string connectionString)
{
    var connection = new SqliteConnection(connectionString);
    connection.Open();

    using var command = connection.CreateCommand();
    command.CommandText = """
        PRAGMA journal_mode = WAL;
        PRAGMA synchronous = NORMAL;
        PRAGMA cache_size = -64000;
        PRAGMA temp_store = MEMORY;
        """;
    command.ExecuteNonQuery();
    return connection;
}
```

## Other habits that help

- Select only the columns you need instead of `SELECT *`.
- Run `PRAGMA optimize;` before closing long-lived connections so the query planner keeps fresh statistics.
- Replace `LIKE '%text%'` searches on large tables with the FTS5 full-text search extension, which is included in the bundled SQLite.
- Run `VACUUM` occasionally after large deletes to shrink the file and defragment it.
- Measure with `EXPLAIN QUERY PLAN` and a stopwatch on your real data before tuning further.
