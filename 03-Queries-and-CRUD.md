# Queries and CRUD

Use parameters for every value that comes from outside your code. They prevent SQL injection and keep the SQL text constant so SQLite can reuse its work.

## A repository for one table

The examples below assume this table and record:

```csharp
public sealed record Note(long Id, string Title, string? Body, DateTime Created);
```

```sql
CREATE TABLE IF NOT EXISTS notes (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    title   TEXT NOT NULL,
    body    TEXT,
    created TEXT NOT NULL
);
```

```csharp
using Microsoft.Data.Sqlite;

public sealed class NoteRepository(string connectionString)
{
    public long Add(string title, string? body)
    {
        using var connection = Open();
        using var command = connection.CreateCommand();
        command.CommandText = """
            INSERT INTO notes (title, body, created)
            VALUES ($title, $body, $created)
            RETURNING id
            """;
        command.Parameters.AddWithValue("$title", title);
        command.Parameters.AddWithValue("$body", (object?)body ?? DBNull.Value);
        command.Parameters.AddWithValue("$created", DateTime.UtcNow);
        return (long)command.ExecuteScalar()!;
    }

    public Note? Get(long id)
    {
        using var connection = Open();
        using var command = connection.CreateCommand();
        command.CommandText = "SELECT id, title, body, created FROM notes WHERE id = $id";
        command.Parameters.AddWithValue("$id", id);
        using var reader = command.ExecuteReader();
        return reader.Read() ? Map(reader) : null;
    }

    public List<Note> Search(string text)
    {
        using var connection = Open();
        using var command = connection.CreateCommand();
        command.CommandText = """
            SELECT id, title, body, created FROM notes
            WHERE title LIKE $pattern
            ORDER BY created DESC
            """;
        command.Parameters.AddWithValue("$pattern", $"%{text}%");

        var results = new List<Note>();
        using var reader = command.ExecuteReader();
        while (reader.Read())
            results.Add(Map(reader));
        return results;
    }

    public bool Rename(long id, string title)
    {
        using var connection = Open();
        using var command = connection.CreateCommand();
        command.CommandText = "UPDATE notes SET title = $title WHERE id = $id";
        command.Parameters.AddWithValue("$title", title);
        command.Parameters.AddWithValue("$id", id);
        return command.ExecuteNonQuery() > 0;   // rows affected
    }

    public bool Delete(long id)
    {
        using var connection = Open();
        using var command = connection.CreateCommand();
        command.CommandText = "DELETE FROM notes WHERE id = $id";
        command.Parameters.AddWithValue("$id", id);
        return command.ExecuteNonQuery() > 0;
    }

    private SqliteConnection Open()
    {
        var connection = new SqliteConnection(connectionString);
        connection.Open();
        return connection;
    }

    private static Note Map(SqliteDataReader reader) => new(
        reader.GetInt64(0),
        reader.GetString(1),
        reader.IsDBNull(2) ? null : reader.GetString(2),
        reader.GetDateTime(3));
}
```

## Parameters

- Parameter names carry a prefix in both the SQL and the code: `$name`, `@name` or `:name`.
- Pass `DBNull.Value` for a SQL NULL; a C# `null` raises an error.
- `AddWithValue` infers the SQLite type from the .NET value. Set the type explicitly when it matters:

```csharp
command.Parameters.Add("$price", SqliteType.Real).Value = 9.99;
```

Never build SQL by concatenating or interpolating user input. Parameters cover values only; table and column names cannot be parameters, so validate those against a fixed list.

## Reading results

| Need | Method |
| --- | --- |
| Many rows | `ExecuteReader()` then `while (reader.Read())` |
| One value (a count, a new id) | `ExecuteScalar()` |
| Rows changed by INSERT, UPDATE, DELETE | `ExecuteNonQuery()` returns the count |
| Column by name | `reader.GetOrdinal("title")`, then `GetString(ordinal)` |
| Nullable column | `reader.IsDBNull(i)` before reading |

## Insert or update in one statement

An upsert inserts a row, or updates it when the key already exists:

```csharp
command.CommandText = """
    INSERT INTO settings (key, value) VALUES ($key, $value)
    ON CONFLICT(key) DO UPDATE SET value = excluded.value
    """;
```

## Async methods

`ExecuteReaderAsync`, `ExecuteNonQueryAsync` and the other async methods exist so that code compiles against the common ADO.NET interfaces, but SQLite does its work synchronously inside the process. They do not free the thread during disk I/O. In a UI or request thread that must stay responsive, run the database work on a background thread with `Task.Run`.

## Dates

`DateTime` values are stored as ISO 8601 text and read back with `GetDateTime`. Store UTC consistently and convert to local time only for display.
