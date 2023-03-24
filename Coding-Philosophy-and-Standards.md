This is work in progress, not much to see here.

- Code is a liability, so always try to have less
- Minimize context switching.

# Data Access
- **Entities** Stock crud actions use a C# library, not stored procedures. For example [Dommel](https://github.com/henkmollema/Dommel) or my own [Dapper.Repository](https://github.com/adamfoneil/Dapper.Repository).
- **Queries** Inline SQL with [Dapper.QX](https://github.com/adamfoneil/Dapper.QX) balances testability and productivity. See also [DapperQueryBuilder](https://github.com/Drizin/DapperQueryBuilder/). LINQ is awesome and I use it wherever possible, but I don't consider it a _total SQL replacement_ since it doesn't handle advanced features very well (CTEs, CROSS APPLY, outer joins, outer join predicates, etc)
- **Deployment** For database object maintenance I use [ModelSync](https://aosoftware.net/modelsync/), and assume a shared dev/QA database instance. I've not had good experiences with EF Migrations.
