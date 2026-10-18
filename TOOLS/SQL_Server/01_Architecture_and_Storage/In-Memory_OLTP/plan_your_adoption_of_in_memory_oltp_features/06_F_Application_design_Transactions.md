---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/plan_your_adoption_of_in_memory_oltp_features/06_F_Application_design_Transactions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan your adoption of In-Memory OLTP Features in SQL Server - F. Application design: Transactions and retry logic

[← E. Limitations of native procs](<05_E_Limitations_of_native_procs.md>) · [overview ↑](<_index.md>) · section 6/6 of [Plan your adoption of In-Memory OLTP Features in SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how the adoption of In-Memory OLTP features in SQL Server affects other aspects of your business system.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A transaction involving a memory-optimized table can become dependent on another transaction that involves the same table. If the count of dependent transactions reaches the allowed maximum, all the dependent transactions fail.

In SQL Server 2016:

- The allowed maximum is eight dependent transactions. Eight is also the limit of transactions that any given transaction can be dependent on.
- The error number is 41839. (In SQL Server 2014 the error number is 41301.)

You can make your Transact-SQL scripts more robust against a possible transaction error by adding *retry logic* to your scripts. Retry logic is more likely to help when UPDATE and DELETE calls are frequent, or if the memory-optimized table is referenced by a foreign key in another table. For details, see:

- [Transactions with Memory-Optimized Tables](<../transactions_with_memory_optimized_tables/_index.md>)
- [Transaction dependency limits with memory optimized tables - Error 41839](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/transaction-dependency-limits-with-memory-optimized-tables-error-41839)

## Related content

- [In-Memory OLTP overview and usage scenarios](<../overview_and_usage_scenarios/_index.md>)
