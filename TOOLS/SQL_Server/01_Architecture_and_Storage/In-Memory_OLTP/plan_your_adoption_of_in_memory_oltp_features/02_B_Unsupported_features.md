---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/plan_your_adoption_of_in_memory_oltp_features/02_B_Unsupported_features"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan your adoption of In-Memory OLTP Features in SQL Server - B. Unsupported features

[← A. Adoption of In-Memory OLTP features](<01_A_Adoption_of_In_Memory_OLTP_featu.md>) · [C. Administrative maintenance →](<03_C_Administrative_maintenance.md>) · section 2/6 of [Plan your adoption of In-Memory OLTP Features in SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how the adoption of In-Memory OLTP features in SQL Server affects other aspects of your business system.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Features that are not supported in certain In-Memory OLTP scenarios are described at:

- [Unsupported SQL Server Features for In-Memory OLTP](<../unsupported_sql_server_features_for_in_memory.md>)

The following subsections highlight some of the more important unsupported features.

### B.1 SNAPSHOT of a database

After the first time that any memory-optimized table or module is created in a given database, no [SNAPSHOT](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-snapshots-sql-server) of the database can ever be taken. The specific reason is that:

- The first memory-optimized item makes it impossible to ever drop the last file from the memory-optimized FILEGROUP; and
- No database that has a file in a memory-optimized FILEGROUP can support a SNAPSHOT.

Normally a SNAPSHOT can be handy for quick testing iterations.

### B.2 Cross-database queries

Memory-optimized tables do not support [cross-database](<../cross_database_queries.md>) transactions. You cannot access another database from the same transaction or the same query that also accesses a memory-optimized table.

Table variables are not transactional. Therefore, [memory-optimized table variables](<../faster_temp_table_and_table_variable_by_using/_index.md>) can be used in cross-database queries.

### B.3 READPAST table hint

No query can apply the READPAST [table hint](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table) to any memory-optimized table.

The READPAST hint is helpful in scenarios where several sessions are each accessing and modifying the same small set of rows, such as in processing a queue.

### B.4 RowVersion, Sequence

- No column can be tagged for [RowVersion](https://learn.microsoft.com/en-us/sql/t-sql/data-types/rowversion-transact-sql) on a memory-optimized table.

- A [SEQUENCE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-sequence-transact-sql) cannot be used with a constraint in a memory-optimized table. For example, you cannot create a DEFAULT constraint with a NEXT VALUE FOR clause. SEQUENCEs can be used with INSERT and UPDATE statements.
