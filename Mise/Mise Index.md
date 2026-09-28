# Mise guide

Mise builds parameterized SQL and maps database rows to application types. It supports SQL Server, PostgreSQL, SQLite, MySQL, and MariaDB.

Start with [Database access with Mise](Getting-Started-Mise) for package installation and your first query.

## Setup and mappings

- [Database setup](Mise-Setup): choose packages and supply configuration or an existing connection.
- [Table mappings](Mise-Tables): define columns, qualifiers, keys, and write metadata.
- [Aliases](Mise-Aliases): reference a table through generated aliases.
- [Relationships](Mise-Relationships): generate forward and reverse join fragments.
- [Result rows](Mise-Result-Rows): map projections, constructors, nullability, and column names.
- [SQL interpolation](Mise-SQL-Interpolation): bind values, insert constant references, and inspect compiled SQL.

## Read SQL

- [Queries](Mise-Queries): build projections and sources, and add clauses conditionally.
- [Filtering](Mise-Filtering): combine predicates, match lists, and use IN or EXISTS subqueries.
- [Joins](Mise-Joins): choose join kinds and map their result shapes.
- [Aggregation](Mise-Aggregation): group rows and filter aggregate results.
- [Paging and ordering](Mise-Paging-and-Ordering): choose stable sort keys, offsets, and seek predicates.
- [Subqueries](Mise-Subqueries): embed scalar queries and derived sources.
- [Set operations](Mise-Set-Operations): combine queries with UNION, INTERSECT, and EXCEPT.
- [Common table expressions](Mise-Common-Table-Expressions): name sources and traverse hierarchies recursively.

## Execution and writes

- [Readers](Mise-Readers): choose list, first-row, scalar, or existence terminals.
- [Streaming](Mise-Streaming): enumerate rows while keeping their resources alive.
- [Writers](Mise-Writers): execute commands and read through the same transaction scope.
- [Inserts](Mise-Inserts): write VALUES rows or insert from a query.
- [Updates](Mise-Updates): assign values, use scalar sources, and interpret affected counts.
- [Deletes](Mise-Deletes): select deletion scope and choose missing-row behavior.
- [Returned rows](Mise-Returned-Rows): retrieve generated IDs and written values across dialects.
- [Custom SQL and procedures](Mise-Custom-SQL-and-Procedures): use full statements, named parameters, and command options.

## Transactions and troubleshooting

- [Transactions](Mise-Transactions): enlist a writer, complete work, and use existing transactions.
- [Resource lifetimes](Mise-Resource-Lifetimes): manage connections, streams, concurrency, and disposal order.
- [Database dialects](Mise-Dialects): compare syntax, output support, and mapping behavior.
- [Diagnostics](Mise-Diagnostics): resolve generator, builder, mapping, and lifecycle errors.

## ASP.NET Core integration

See [Mise in ASP.NET Core](AspNetCore-Mise) for named connection strings, database bundles, complete handlers, and Provider ownership.
