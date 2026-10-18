---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/simulating_an_if_while_exists_statement_in_a"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/simulating-an-if-while-exists-statement-in-a-natively-compiled-module"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Simulate an IF-WHILE EXISTS statement in a natively compiled module

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/simulating-an-if-while-exists-statement-in-a-natively-compiled-module)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to simulate the EXISTS clause in conditional statements, which is not supported by natively compiled stored procedures in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/simulating-an-if-while-exists-statement-in-a-natively-compiled-module](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/simulating-an-if-while-exists-statement-in-a-natively-compiled-module); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Natively compiled stored procedures do not support the `EXISTS` clause in conditional statements such as `IF` and `WHILE`.

The following example illustrates a workaround using a `BIT` variable with a `SELECT` statement to simulate an `EXISTS` clause:

```sql
DECLARE @exists BIT = 0;
SELECT TOP 1 @exists = 1 FROM MyTable WHERE ...;
IF @exists = 1;
```

## Related content

- [A Guide to Query Processing for Memory-Optimized Tables](<a_guide_to_query_processing_for_memory_optimi/_index.md>)
- [Transact-SQL Constructs Not Supported by In-Memory OLTP](<transact_sql_constructs_not_supported_by_in_m/_index.md>)
