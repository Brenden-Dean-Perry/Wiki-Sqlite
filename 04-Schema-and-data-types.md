# Schema and data types

SQLite stores values with dynamic types: a column's declared type is a preference, called affinity, rather than a strict rule. Declare a table `STRICT` when you want type enforcement.

## Storage classes and affinity

Every stored value is one of five storage classes: NULL, INTEGER, REAL, TEXT or BLOB. A column's declared type name maps to an affinity by these rules, checked in order:

| Declared type contains | Affinity | Examples |
| --- | --- | --- |
| `INT` | INTEGER | INT, BIGINT, INTEGER |
| `CHAR`, `CLOB`, `TEXT` | TEXT | VARCHAR(50), TEXT |
| `BLOB`, or no type | BLOB | BLOB |
| `REAL`, `FLOA`, `DOUB` | REAL | REAL, FLOAT, DOUBLE |
| anything else | NUMERIC | DECIMAL, BOOLEAN, DATE |

## How .NET types are stored

| .NET type | Stored as | Notes |
| --- | --- | --- |
| `bool` | INTEGER | 0 or 1 |
| `byte`, `short`, `int`, `long` | INTEGER | Up to 64-bit signed |
| `float`, `double` | REAL | 8-byte floating point |
| `decimal` | TEXT | Keeps precision, but SQL sorts and sums it as text; use integer cents when SQL must do the math |
| `string` | TEXT | UTF-8 |
| `byte[]` | BLOB | Raw bytes |
| `DateTime`, `DateTimeOffset` | TEXT | ISO 8601 format |
| `TimeSpan` | TEXT | `d.hh:mm:ss` format |
| `Guid` | TEXT | Store as `byte[]` for a BLOB instead |
| enum | INTEGER | Underlying numeric value |

## Strict tables

A `STRICT` table (SQLite 3.37 and later) rejects values that do not match the declared type. Pair it with `CHECK` constraints for rules the type cannot express.

```sql
CREATE TABLE products (
    id          INTEGER PRIMARY KEY,
    name        TEXT    NOT NULL,
    price_cents INTEGER NOT NULL CHECK (price_cents >= 0),
    active      INTEGER NOT NULL DEFAULT 1 CHECK (active IN (0, 1))
) STRICT;
```

In a strict table the allowed types are INT, INTEGER, REAL, TEXT, BLOB and ANY.

## Keys and relationships

- A column declared `INTEGER PRIMARY KEY` is an alias for the internal rowid, so lookups by id are the fastest path in the table.
- `AUTOINCREMENT` is rarely needed. It only guarantees ids are never reused after deletes, at a small cost.
- Foreign keys are enforced only when enabled for the connection. Set `Foreign Keys=True` in the connection string.

```sql
CREATE TABLE orders (
    id          INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
    placed      TEXT    NOT NULL
);
```

## Versioned migrations in C#

The database header holds an integer `user_version` that your application can use as a schema version. This runner applies each missing step in its own transaction:

```csharp
using Microsoft.Data.Sqlite;

public static class Migrator
{
    private static readonly string[] Steps =
    [
        "CREATE TABLE notes (id INTEGER PRIMARY KEY, title TEXT NOT NULL)",
        "ALTER TABLE notes ADD COLUMN body TEXT",
        "CREATE INDEX ix_notes_title ON notes(title)"
    ];

    public static void Apply(SqliteConnection connection)
    {
        var current = GetVersion(connection);
        for (var version = current; version < Steps.Length; version++)
        {
            using var transaction = connection.BeginTransaction();
            Run(connection, transaction, Steps[version]);
            Run(connection, transaction, $"PRAGMA user_version = {version + 1}");
            transaction.Commit();
        }
    }

    private static int GetVersion(SqliteConnection connection)
    {
        using var command = connection.CreateCommand();
        command.CommandText = "PRAGMA user_version";
        return Convert.ToInt32(command.ExecuteScalar());
    }

    private static void Run(SqliteConnection connection, SqliteTransaction transaction, string sql)
    {
        using var command = connection.CreateCommand();
        command.Transaction = transaction;
        command.CommandText = sql;
        command.ExecuteNonQuery();
    }
}
```

Call `Migrator.Apply(connection)` right after opening the connection at startup. A new file starts at version 0 and runs every step; an existing file runs only the steps it has not seen.

## Changing an existing table

`ALTER TABLE` supports `ADD COLUMN`, `RENAME COLUMN`, `RENAME TO` and `DROP COLUMN` (3.35 and later). Changing a column's type or constraints needs the rebuild pattern inside one transaction: create a new table, copy the rows with `INSERT INTO ... SELECT`, drop the old table, then rename the new one.
