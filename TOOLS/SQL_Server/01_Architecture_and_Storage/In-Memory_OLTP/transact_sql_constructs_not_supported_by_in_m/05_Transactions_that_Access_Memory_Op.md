---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transact_sql_constructs_not_supported_by_in_m/05_Transactions_that_Access_Memory_Op"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transact-SQL Constructs Not Supported by In-Memory OLTP - Transactions that Access Memory-Optimized Tables

[← Natively Compiled Stored Procedures and User-Defined Functions](<04_Natively_Compiled_Stored_Procedure.md>) · [overview ↑](<_index.md>) · section 5/5 of [Transact-SQL Constructs Not Supported by In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn which Transact-SQL features are not supported for memory-optimized tables, natively compiled stored procedures, and user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the Transact-SQL features and keywords that can appear in the message text of an error involving transactions that access memory-optimized tables, as well as the corrective action to resolve the error.  
  
|Type|Name|Resolution|  
|----------|----------|----------------|  
|Feature|savepoint|Creating explicit savepoints in transactions that access memory-optimized tables is not supported.|  
|Feature|bound transaction|Bound sessions cannot participate in transactions that access memory-optimized tables. Do not bind the session before executing the procedure.|  
|Feature|DTC|Transactions that access memory-optimized tables cannot be distributed transactions.|

## Related content

- [Plan your adoption of In-Memory OLTP Features in SQL Server](<../plan_your_adoption_of_in_memory_oltp_features/_index.md>)
