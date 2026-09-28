# Database access with Mise

Mise builds parameterized SQL, executes queries and commands, and maps result rows to C# types. Partie can provide its reader and writer to handlers and include database writes in a request transaction.

## Install Mise

Install `Brigade.Net.Mise` and one runtime and analyzer pair for the database used by a mapped type:

| Database | Runtime package | Analyzer package |
|---|---|---|
| SQL Server | `Brigade.Net.Mise.SqlServer` | `Brigade.Net.Mise.Engines.SqlServer` |
| PostgreSQL | `Brigade.Net.Mise.PostgreSQL` | `Brigade.Net.Mise.Engines.PostgreSQL` |
| SQLite | `Brigade.Net.Mise.SQLite` | `Brigade.Net.Mise.Engines.SQLite` |
| MySQL | `Brigade.Net.Mise.MySQL` | `Brigade.Net.Mise.Engines.MySQL` |
| MariaDB | `Brigade.Net.Mise.MariaDb` | `Brigade.Net.Mise.Engines.MariaDb` |

The runtime package includes its ADO.NET provider. The analyzer generates table references, relationship joins, and row mapping code. Each mapped type uses one engine.

For PostgreSQL, run:

```sh
dotnet add package Brigade.Net.Mise
dotnet add package Brigade.Net.Mise.PostgreSQL
dotnet add package Brigade.Net.Mise.Engines.PostgreSQL
```

## Map a table

Mark a static partial class with the engine table attribute. Each mapped property needs a `[Column]` attribute. The generator creates quoted table and column fragments for use in SQL builders.

```csharp
using Brigade.Net.Mise;
using Brigade.Net.Mise.PostgreSQL;

[PostgreSqlTable("courses")]
public static partial class CourseTblPostgreSql
{
    [Column("course_id"), PrimaryKey]
    private static int Id { get; }

    [Column("course_code")]
    private static string Code { get; }

    [Column("title")]
    private static string Title { get; }
}
```

The generator emits `Table`, `IdCol`, `CodeCol`, and `TitleCol`. Use the generated fragments with the `:raw` format specifier. Table names and aliases can also be declared with `[Schema]`, `[Database]`, and `[Alias]`; `[Relationship]` generates join fragments between mapped tables. See the [Mise guide](../Mise/Index) for mapping options.

## Map query results

Mark a partial result type with `[Mise]`. Map every property with `[Column]`, naming the database result column. Select each mapped property once under that name. A missing or duplicate result column causes a mapping error. Nullable properties accept SQL `NULL`; non-nullable properties do not.

```csharp
using Brigade.Net.Mise;
using Brigade.Net.Mise.PostgreSQL;

[Mise]
public sealed partial record CourseRow
{
    [Column("course_id")]
    public required int CourseId { get; init; }

    [Column("course_code")]
    public required string CourseCode { get; init; }

    [Column("title")]
    public required string Title { get; init; }
}
```

The engine analyzer generates `IRow<CourseRow>` and the reader uses it to materialize result rows.

## Build and execute a query

Use the query builder for your database engine. Interpolated values become bound parameters. Use `:raw` only for trusted SQL fragments such as generated table and column constants.

```csharp
var query = new PostgreSqlQueryBuilder()
    .Select($"{CourseTblPostgreSql.IdCol:raw}")
    .Select($"{CourseTblPostgreSql.CodeCol:raw}")
    .Select($"{CourseTblPostgreSql.TitleCol:raw}")
    .From($"{CourseTblPostgreSql.Table:raw}")
    .Where($"{CourseTblPostgreSql.CodeCol:raw} = {courseCode}")
    .OrderBy($"{CourseTblPostgreSql.IdCol:raw}");

Result<List<CourseRow>> result = await reader.ListAsync<CourseRow>(query, cancellationToken);
```

Query builders also support joins, grouping, paging, set operations, common table expressions, and subqueries. Reader terminals include `ListAsync<T>`, `StreamAsync<T>`, `FirstOrNotFoundAsync<T>`, `ScalarAsync<T>`, and `ExistsAsync`. Row methods require `T : IRow<T>`.

## Build and execute a command

Command builders provide INSERT, UPDATE, and DELETE operations. Interpolated values remain parameters here too.

```csharp
var command = new PostgreSqlCommandBuilder()
    .Update($"{CourseTblPostgreSql.Table:raw}")
    .Set($"title = {title}")
    .Where($"{CourseTblPostgreSql.IdCol:raw} = {courseId}");

Result<int> affected = await writer.ExecuteAsync(command, cancellationToken);
```

For INSERT, specify columns and one or more values rows, or use a query source. Leave generated and computed columns out of the column list. PostgreSQL and SQLite can return rows from INSERT, UPDATE, and DELETE; SQL Server uses `OutputInserted` for INSERT and UPDATE; MariaDB supports `Returning` for INSERT and DELETE; MySQL has no command-builder returning clause. Use `ReturningListAsync<T>`, `ReturningFirstOrNotFoundAsync<T>`, or `ExecuteScalarAsync<T>` to read returned values. See the [INSERT guide](../Mise/Index) and [UPDATE guide](../Mise/Index) for engine details.

## Use Mise from Partie

Install the ASP.NET Core Partie packages and the Mise integration package for the database in the project that defines routes:

```sh
dotnet add package Brigade.Net.Partie.AspNetCore
dotnet add package Brigade.Net.Partie.Engines.AspNetCore
dotnet add package Brigade.Net.Partie.Extensions.Mise.PostgreSQL
```

The integration package includes the shared reader, writer, transaction providers, the PostgreSQL configuration provider, and the PostgreSQL runtime. Use the corresponding `Brigade.Net.Partie.Extensions.Mise.<Engine>` package for another database.

Add the named connection string to application configuration:

```json
{
  "ConnectionStrings": {
    "CourseDatabase": "Host=localhost;Database=courses;Username=app;Password=change-me"
  }
}
```

Put the HTTP result bundle and core Partie bundle on the root route group. Add the database bundle to the group or route that uses that database. The database bundle registers its configuration provider, reader, transaction, and writer in the required order.

```csharp
[PartieSystemBundle]
[AspNetSystemBundle]
[MisePostgreSqlBundle("CourseDatabase")]
[BrigadeGroup("/api/v1")]
public static partial class ApiRoutes
{
    [BrigadeGroup("/courses")]
    private static partial class Courses
    {
        [CourseSearchHandlerRoute.Get]
        static partial void Search();

        [CourseUpdateHandlerRoute.Put]
        static partial void Update();
    }
}
```

The bundle attribute names are `[MiseSqlServerBundle(name)]`, `[MisePostgreSqlBundle(name)]`, `[MiseSqliteBundle(name)]`, `[MiseMySqlBundle(name)]`, and `[MiseMariaDbBundle(name)]`. The connection string name is passed to the generated configuration provider, which reads `IConfiguration.GetConnectionString(name)`.

Request a reader with `[Provide] DbReader` in a query handler context. Request a writer with `[Provide] DbWriter` in a command handler context. Partie supplies the writer from its transaction, so put `[PartieSystemBundle]` on the root group to enable UnitOfWork commit and rollback.

```csharp
public sealed record CourseSearchContext([Provide] DbReader Reader);

public sealed class CourseSearchHandler
    : IQueryHandler<CourseSearchQuery, IReadOnlyList<CourseRow>, CourseSearchContext>
{
    public static Task<Result<IReadOnlyList<CourseRow>>> RunAsync(
        CourseSearchContext ctx,
        CourseSearchQuery query,
        CancellationToken ct)
    {
        var sql = new PostgreSqlQueryBuilder()
            .Select($"{CourseTblPostgreSql.IdCol:raw}")
            .Select($"{CourseTblPostgreSql.CodeCol:raw}")
            .Select($"{CourseTblPostgreSql.TitleCol:raw}")
            .From($"{CourseTblPostgreSql.Table:raw}")
            .Where($"{CourseTblPostgreSql.CodeCol:raw} = {query.CourseCode}");

        return ctx.Reader.ListAsync<CourseRow>(sql, ct);
    }
}
```

## Results and transactions

Reader and writer operations return `Result<T>` values. A list query with no matches returns an empty list. A first-row query with no match returns `NotFound`; scalar queries return null when there is no row or the value is SQL `NULL`. `ExecuteAsync` returns the affected row count, including zero. Database and provider errors can throw exceptions.

Partie's UnitOfWork commits successful and deprecated command results. Failures roll back, as do exceptions and cancellation. The database writer owns its transaction and Partie disposes it through the UnitOfWork.

## Further reading

See the [Mise guide](../Mise/Index) for table aliases, relationships, complete builder APIs, and database-specific behavior. See [Partie with Mise](../Integrations/Partie-Mise) for the integration overview and [CQRS routing with Partie](Partie) for handler and route contracts.
