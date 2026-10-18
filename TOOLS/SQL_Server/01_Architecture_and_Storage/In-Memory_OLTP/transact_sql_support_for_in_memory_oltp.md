---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transact_sql_support_for_in_memory_oltp"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-support-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transact-SQL Support for In-Memory OLTP

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-support-for-in-memory-oltp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Transact-SQL statements that include syntax options to support In-Memory OLTP. Use links to additional references about supported features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-support-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-support-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  The following Transact-SQL statements include syntax options to support In-Memory OLTP:  
  
-   [ALTER DATABASE File and Filegroup Options &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-file-and-filegroup-options) (added **MEMORY_OPTIMIZED_DATA**)  
  
-   [ALTER TRIGGER &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-trigger-transact-sql)  
  
-   [CREATE DATABASE &#40;SQL Server Transact-SQL&#41;](<../../08_Operations/Installation_and_Configuration/create_database_transact_sql/_index.md>) (added **MEMORY_OPTIMIZED_DATA**)  
  
-   [CREATE PROCEDURE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql)  
  
-   [CREATE TABLE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql)  
  
-   [CREATE TRIGGER &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-trigger-transact-sql)  
  
-   [CREATE TYPE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-type-transact-sql)  
  
-   [DECLARE @local_variable &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/declare-local-variable-transact-sql)   
    In a natively compiled stored procedure, you can declare a variable as **NOT NULL**. You cannot do so in a regular stored procedure.  
  
 **AUTO_UPDATE_STATISTICS** can be **ON** for memory-optimized tables, starting with SQL Server 2016. For more information, see [sp_autostats &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-autostats-transact-sql).  
  
 [SET STATISTICS XML &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-xml-transact-sql) ON is not supported for natively compiled stored procedures.  
  
 For information on unsupported features, see [Transact-SQL Constructs Not Supported by In-Memory OLTP](<transact_sql_constructs_not_supported_by_in_m/_index.md>).  
  
 For information about supported constructs in and on natively compiled stored procedures, see [Supported Features for Natively Compiled T-SQL Modules](<supported_features_for_natively_compiled_t_sq/_index.md>) and [Supported DDL for Natively Compiled T-SQL modules](<supported_ddl_for_natively_compiled_t_sql_mod.md>).  
  
## Related content

- [In-Memory OLTP overview and usage scenarios](<overview_and_usage_scenarios/_index.md>)
- [A Guide to Query Processing for Memory-Optimized Tables](<a_guide_to_query_processing_for_memory_optimi/_index.md>)
- [Unsupported SQL Server Features for In-Memory OLTP](<unsupported_sql_server_features_for_in_memory.md>)
