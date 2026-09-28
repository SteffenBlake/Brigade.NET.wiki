# Partie guide

Partie connects typed handlers to routes and binds request data to application types. Providers and Parties add values and shared behavior to handlers.

## Start with bundles

Use built-in bundles before registering their Parties individually:

1. Add `[PartieSystemBundle]` to the root route group for HTTP result mapping and command unit-of-work handling.
2. If the API uses Expo, add `[ExpoSystemBundle]` after it to validate requests.
3. Add the database bundle to each route group that uses that database. For PostgreSQL, use `[MisePostgreSqlBundle("ConnectionName")]`; it provides the named connection, query readers, and command writers with transactions.
4. Add individual Parties only when a route needs a custom scope or order. Do not register a Party already included in an enclosing bundle a second time.

```csharp
using Brigade.Net.Partie;
using Brigade.Net.Partie.Engines.AspNetCore;
using Brigade.Net.Partie.Extensions.Expo;
using Brigade.Net.Partie.Extensions.Mise.PostgreSQL;
using PartieSystemBundleAttribute = Brigade.Net.Partie.AspNetCore.PartieSystemBundleAttribute;

[BrigadeGroup("/api/v1")]
[PartieSystemBundle]
[ExpoSystemBundle]
public static partial class ApiRoutes
{
    [BrigadeGroup("/courses")]
    [MisePostgreSqlBundle("CourseDatabase")]
    private static partial class Courses
    {
        [CourseSearchHandlerRoute.Get]
        public static partial void Search();
    }
}
```

Use individual Parties when a route needs only one behavior or a different order. For behavior shared by your own routes, define a record bundle whose primary constructor lists the Providers, Parties, or nested bundles in the order they should run. The compiler generates an attribute with the record’s name; use it on a route or group.

Begin with [CQRS routing with Partie](../Getting-Started/Partie), then add [Expo validation](../Getting-Started/Expo) or [Mise database access](../Getting-Started/Mise) as needed.

## Topics

- Request types and binding from paths, query parameters, metadata, JSON, and forms.
- Handler contexts and `[Inject]`, `[Provide]`, `[Decorate]`, and `[Parameter]` values.
- Providers, ordered Parties, route groups, and route policies.
- Generated route attributes, HTTP result mapping, and unit of work.
