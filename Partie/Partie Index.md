# Partie guide

Partie connects typed query and command handlers to application operations. Requests carry input, contexts supply dependencies, and Providers and Parties add values and shared behavior around handlers.

## Requests and handlers

- [Requests](Partie-Requests): define query and command input.
- [Handlers](Partie-Handlers): implement operations, choose result types, and pass cancellation to services.
- [Contexts](Partie-Contexts): receive services, provided values, earlier values, and registration parameters.

## Shared behavior

- [Providers](Partie-Providers): create values on demand and share them within an invocation.
- [Parties](Partie-Parties): run ordered steps, stop an operation early, and wrap downstream work.
- [Generic matching](Partie-Generic-Matching): apply reusable behavior to selected request and result types.
- [Bundles](Partie-Bundles): register related steps together and forward configuration.

## Outcomes

- [Results](Partie-Results): return values and failures, inspect cases, and transform results.
- [Unit of work](Partie-Unit-of-Work): commit and roll back command resources.

## Framework integrations

See [ASP.NET Core](AspNetCore-Index) for HTTP binding, routes, policies, response mapping, and integration bundles. Start with [CQRS routing with Partie](Getting-Started-Partie) for package installation and your first endpoint.
