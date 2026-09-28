# Partie with Expo

Install the Expo model packages in the project that contains the request models, and the Partie integration packages in the web/API project. With `[ExpoValidationPartie]` and `[HttpResultPartie]` on the route group, invalid requests receive HTTP 400 with a ProblemDetails-shaped body listing field errors.

Call `AddOpenApi(options => options.AddExpo())` to show model constraints in the OpenAPI schema.

Start with [CQRS routing with Partie](../Getting-Started/Partie) and [Validation with Expo](../Getting-Started/Expo).
