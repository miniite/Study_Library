---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/supported_ddl_for_natively_compiled_t_sql_mod"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-ddl-for-natively-compiled-t-sql-modules"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported DDL for Natively Compiled T-SQL modules

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-ddl-for-natively-compiled-t-sql-modules)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about supported DDL constructs for natively compiled T-SQL modules, such as stored procedures, scalar UDFs, inline TVFs, and triggers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-ddl-for-natively-compiled-t-sql-modules](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-ddl-for-natively-compiled-t-sql-modules); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  This topic lists the supported DDL constructs for natively compiled T-SQL modules, such as stored procedures, scalar UDFs, inline TVFs, and triggers.  
  
 For information on features and T-SQL surface area that can be used as part of natively compiled T-SQL modules, see [Supported Features for Natively Compiled T-SQL Modules](<supported_features_for_natively_compiled_t_sq/_index.md>).  
  
 For information about unsupported constructs, see [Transact-SQL Constructs Not Supported by In-Memory OLTP](<transact_sql_constructs_not_supported_by_in_m/_index.md>).  
  
 The following are supported:  
  
-   [CREATE PROCEDURE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql)  
  
-   [DROP PROCEDURE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-procedure-transact-sql)  
  
-   [ALTER PROCEDURE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-procedure-transact-sql)  
  
-   [SELECT &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql) and INSERT SELECT statements  
  
-   SCHEMABINDING and BEGIN ATOMIC (required for natively compiled stored procedures)  
  
     For more information, see [Creating Natively Compiled Stored Procedures](<creating_natively_compiled_stored_procedures.md>).  
  
-   NATIVE_COMPILATION  
  
     For more information, see [Native Compilation of Tables and Stored Procedures](<native_compilation_of_tables_and_stored_proce/_index.md>).  
  
-   Parameters and variables can be declared as NOT NULL (available only for natively compiled modules: natively compiled stored procedures and natively compiled, scalar user-defined functions).  
  
-   Table-valued parameters.  
  
     For more information, see [Use Table-Valued Parameters &#40;Database Engine&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/tables/use-table-valued-parameters-database-engine).  
  
-   EXECUTE AS OWNER, SELF, CALLER and user.  
  
-   GRANT and DENY permissions on tables and procedures.  
  
     For more information, see [GRANT Object Permissions &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/grant-object-permissions-transact-sql) and [DENY Object Permissions &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/deny-object-permissions-transact-sql).  
  
## Related content

- [A Guide to Query Processing for Memory-Optimized Tables](<a_guide_to_query_processing_for_memory_optimi/_index.md>)
