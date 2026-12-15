# Dapper and EF Core

Both libraries sit on top of `Microsoft.Data.Sqlite`. Dapper trims the boilerplate of raw SQL, and Entity Framework Core replaces most SQL with LINQ and migrations.

| Approach | Best when | Trade-off |
| --- | --- | --- |
| Raw ADO.NET | You want full control and the fewest dependencies | The most code per query |
| Dapper | You like writing SQL but not mapping code | Type quirks for values stored as TEXT |
| EF Core | You want LINQ, change tracking and migrations | Heavier, and some SQL features do not translate |

## Dapper

```bash
dotnet add package Dapper
```

```csharp
using Dapper;
using Microsoft.Data.Sqlite;

public sealed record Tag(long Id, string Name);

using var connection = new SqliteConnection(connectionString);

connection.Execute("INSERT INTO tags (name) VALUES (@Name)", new { Name = "csharp" });

var tags = connection
    .Query<Tag>("SELECT id, name FROM tags WHERE name LIKE @pattern", new { pattern = "c%" })
    .ToList();

var count = connection.ExecuteScalar<long>("SELECT COUNT(*) FROM tags");
```

Dapper opens the connection when needed and maps columns to properties by name, ignoring case. Values stored as TEXT, such as `Guid` and `DateTimeOffset`, may need a custom `SqlMapper.TypeHandler<T>`.

## Entity Framework Core

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

```csharp
using Microsoft.EntityFrameworkCore;

public class Note
{
    public long Id { get; set; }
    public string Title { get; set; } = "";
    public string? Body { get; set; }
    public DateTime Created { get; set; }
}

public class AppDbContext : DbContext
{
    public DbSet<Note> Notes => Set<Note>();

    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseSqlite("Data Source=app.db");
}
```

```csharp
using var db = new AppDbContext();
db.Database.Migrate();   // applies migrations; EnsureCreated() suits quick prototypes

db.Notes.Add(new Note { Title = "Hello EF Core", Created = DateTime.UtcNow });
db.SaveChanges();

var recent = db.Notes
    .Where(n => n.Title.Contains("EF"))
    .OrderByDescending(n => n.Created)
    .ToList();
```

Enable WAL once at startup, since EF Core does not set it for you:

```csharp
db.Database.ExecuteSqlRaw("PRAGMA journal_mode = WAL;");
```

### SQLite provider limits to know

- `decimal` is stored as TEXT, so ordering and aggregates such as `Sum` on a decimal column are not translated to SQL. Store money as integer cents or convert to `double` when SQL must do the math.
- Many `ALTER TABLE` changes are unsupported by SQLite, so EF Core migrations rebuild the table behind the scenes for those changes.
- Calling `DbContext` from several threads at once is unsafe. Create one context per unit of work, as with connections.
