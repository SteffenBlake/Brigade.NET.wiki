# HTTP results

The ASP.NET Core integration maps `Result<T>` outcomes to HTTP status codes and writes their payloads as JSON. See [Results](Partie-Results) for creating and inspecting outcomes.

## Enable HTTP mapping

Register the HTTP bundle before the behavior whose results it should map:

```csharp
[BrigadeGroup("/api/v1")]
[AspNetSystemBundle]
[PartieSystemBundle]
[ExpoSystemBundle]
public static partial class ApiRoutes
{
    ...
}
```

`[AspNetSystemBundle]` contains `HttpResultPartie`. It surrounds downstream steps and maps their returned results, including early failures from validation or access checks.

| Result | HTTP status |
|---|---|
| `Success<T>` | 200 OK |
| `Deprecated<T>` | 200 OK |
| Successful or deprecated `Result<Unit>` | 204 No Content |
| `Error` | Its `Status`, or 400 Bad Request |
| `NotFound` | 404 Not Found |
| `Conflict` | 409 Conflict |
| `Forbidden` | 403 Forbidden |
| `GatewayError` | 502 Bad Gateway |
| `TimeoutResult` | 504 Gateway Timeout |

Without `HttpResultPartie`, JSON still writes the payload, but these status mappings do not apply; responses generally use HTTP 200 unless other framework code chooses a status.

## Response bodies

A successful `CourseSearchResult` serializes as the course itself:

```json
{
  "courseId": 42,
  "title": "Introduction to Biology"
}
```

There is no result-case wrapper around it. Failure responses serialize their failure payload instead. JSON options and the runtime payload type affect the output. Successful and deprecated `Result<Unit>` responses have no body when HTTP mapping is enabled.

## Mark a successful response as deprecated

Return `Deprecated<T>` to keep a successful payload while telling consumers when it became deprecated:

```csharp
Result<CourseSearchResult> result = new Deprecated<CourseSearchResult>(
    new CourseSearchResult(42, "Introduction to Biology"),
    new DateTime(2026, 9, 1, 0, 0, 0, DateTimeKind.Utc),
    "Use the v2 course endpoint."
);
```

HTTP mapping uses the normal success status and adds a `Deprecation` header with `@` followed by Unix seconds. The response body contains only the value; it omits the deprecation message. This header marks the deprecation date, rather than an endpoint shutdown date. Deprecated command results also commit their unit of work.

See [ASP.NET Core bundles](AspNetCore-Bundles) for registration order.
