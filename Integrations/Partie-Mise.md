# Partie with Mise

The Partie and Mise integration lets handlers use the database configured for their route group. Set an engine-specific provider such as `[PostgreSqlDbConfigProvider("ConnectionName")]` on the route group. It reads the named connection string and supplies the database factory.

Queries receive a reader. Commands receive a writer and run under `[UnitOfWorkPartie]`, which commits successful results and rolls back failures or exceptions.

Start with [CQRS routing with Partie](../Getting-Started/Partie) and [Database access with Mise](../Getting-Started/Mise).
