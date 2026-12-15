# Standalone file benefits

A SQLite database is one self-contained file, so data, schema and indexes travel with the application. This page shows the C# patterns that take advantage of that.

## Deploy the database with the application

Store per-user data in the platform's local application-data folder and let SQLite create the file on first run. There is no installer step and no server to provision.

```csharp
using Microsoft.Data.Sqlite;

static string GetDatabasePath(string appName)
{
    var folder = Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
        appName);
    Directory.CreateDirectory(folder);
    return Path.Combine(folder, "app.db");
}

var connectionString = new SqliteConnectionStringBuilder
{
    DataSource = GetDatabasePath("MyApp"),
    Mode = SqliteOpenMode.ReadWriteCreate,
    ForeignKeys = true
}.ToString();
```

## Use the file as your document format

When each document is its own SQLite file, "Open" is a connection and "Save a copy" is a file copy. Two header fields mark the file as yours: `application_id` identifies the application, and `user_version` tracks the schema version.

```csharp
public sealed class DocumentFile : IDisposable
{
    private const int AppId = 0x4D594150; // marks files created by this app
    private readonly SqliteConnection _connection;

    private DocumentFile(SqliteConnection connection) => _connection = connection;

    public static DocumentFile Create(string path)
    {
        var doc = Open(path);
        doc.Execute($"PRAGMA application_id = {AppId}");
        doc.Execute("PRAGMA user_version = 1");
        doc.Execute("CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY, body TEXT NOT NULL)");
        return doc;
    }

    public static DocumentFile Open(string path)
    {
        var connectionString = new SqliteConnectionStringBuilder
        {
            DataSource = path,
            Pooling = false   // release the file handle when the document closes
        }.ToString();

        var connection = new SqliteConnection(connectionString);
        connection.Open();
        return new DocumentFile(connection);
    }

    public void SaveCopy(string destinationPath)
    {
        using var destination = new SqliteConnection($"Data Source={destinationPath}");
        _connection.BackupDatabase(destination);
    }

    private void Execute(string sql)
    {
        using var command = _connection.CreateCommand();
        command.CommandText = sql;
        command.ExecuteNonQuery();
    }

    public void Dispose() => _connection.Dispose();
}
```

With connection pooling on (the default), a closed connection can keep the file handle open, which blocks `File.Delete` and `File.Move`. Turn pooling off for document-style files, or call `SqliteConnection.ClearAllPools()` before moving or deleting the file.

## Fast, isolated tests

An in-memory database needs no cleanup and no shared state between tests. It exists only while its connection stays open.

```csharp
public sealed class NotesTests : IDisposable
{
    private readonly SqliteConnection _connection = new("Data Source=:memory:");

    public NotesTests()
    {
        _connection.Open();   // the database lives as long as this connection
        using var command = _connection.CreateCommand();
        command.CommandText = "CREATE TABLE notes (id INTEGER PRIMARY KEY, title TEXT NOT NULL)";
        command.ExecuteNonQuery();
    }

    [Fact]
    public void Insert_returns_the_new_id()
    {
        using var command = _connection.CreateCommand();
        command.CommandText = "INSERT INTO notes (title) VALUES ('first') RETURNING id";
        Assert.Equal(1L, (long)command.ExecuteScalar()!);
    }

    public void Dispose() => _connection.Dispose();
}
```

To let several connections in one process see the same in-memory database, use a named shared in-memory database: `Data Source=TestDb;Mode=Memory;Cache=Shared`.

## Ship a read-only reference database

Lookup data such as postal codes, product catalogs or translations can be built once and shipped as a file. Mark it to copy to the output folder, then open it read-only.

```xml
<ItemGroup>
  <Content Include="Data\reference.db" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

```csharp
var path = Path.Combine(AppContext.BaseDirectory, "Data", "reference.db");
using var connection = new SqliteConnection($"Data Source={path};Mode=ReadOnly");
connection.Open();
```

## Move, inspect and share the file

Because the database is a plain file, any SQLite tool can open it: the `sqlite3` command-line shell, DB Browser for SQLite, or a DataGrip-style IDE. A customer can attach the file to a support ticket and you see exactly the data they see.

```bash
sqlite3 app.db ".tables"
sqlite3 app.db ".schema notes"
sqlite3 -header -column app.db "SELECT * FROM notes LIMIT 5"
```

In WAL journal mode, recent commits can sit in companion files named `app.db-wal` and `app.db-shm`. Copying only `app.db` while the database is in use can miss them. Use the backup API on the Backup and portability page for a safe copy.
