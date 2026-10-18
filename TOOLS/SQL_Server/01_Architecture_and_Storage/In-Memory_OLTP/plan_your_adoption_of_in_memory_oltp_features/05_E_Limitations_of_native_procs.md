---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/plan_your_adoption_of_in_memory_oltp_features/05_E_Limitations_of_native_procs"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan your adoption of In-Memory OLTP Features in SQL Server - E. Limitations of native procs

[← D. Performance](<04_D_Performance.md>) · [F. Application design: Transactions and retry logic →](<06_F_Application_design_Transactions.md>) · section 5/6 of [Plan your adoption of In-Memory OLTP Features in SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how the adoption of In-Memory OLTP features in SQL Server affects other aspects of your business system.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Particular elements of Transact-SQL are not supported in natively compiled T-SQL modules, including stored procedures. For details about which features are supported, see:

- [Supported Features for Natively Compiled T-SQL Modules](<../supported_features_for_natively_compiled_t_sq/_index.md>)

For considerations when migrating a Transact-SQL module that uses unsupported features to be natively compiled, see:

- [Migration Issues for Natively Compiled Stored Procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>)

Besides limitations on certain elements of Transact-SQL, there are also limitations on query operators supported in natively compiled T-SQL modules. Because of these limitations, natively compiled stored procedures are not suitable for analytical queries that process large data sets.

#### No parallel processing in a native proc

Parallel processing cannot be a part of any query plan for a native proc. Native procs are always single-threaded.

#### Join types

Both hash joins and merge joins cannot be a part of any query plan for a native proc. Nested loop joins are used.

#### No hash aggregation

When the query plan for a native proc requires an aggregation phase, only stream aggregation is available. Hash aggregation is not supported in a query plan for a native proc.

- Hash aggregation is better when data from a large number of rows must be aggregated.
