---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/supported_features_for_natively_compiled_t_sq/03_Built_in_Functions_in_Natively_Com"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported Features for Natively Compiled T-SQL Modules - Built-in Functions in Natively Compiled Modules

[← Control-of-flow language](<02_Control_of_flow_language.md>) · [Limitations on Sorting →](<04_Limitations_on_Sorting.md>) · section 3/4 of [Supported Features for Natively Compiled T-SQL Modules](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about T-SQL surface area and supported features in the body of natively compiled T-SQL modules, like stored procedures and scalar user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following functions are supported in constraints on memory-optimized tables and in natively compiled T-SQL modules.  

-   All [Mathematical Functions &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/functions/mathematical-functions-transact-sql)  

-   Date functions: CURRENT_TIMESTAMP, DATEADD, DATEDIFF, DATEFROMPARTS, DATEPART, DATETIME2FROMPARTS, DATETIMEFROMPARTS, DAY, EOMONTH, GETDATE, GETUTCDATE, MONTH, SMALLDATETIMEFROMPARTS, SYSDATETIME, SYSUTCDATETIME, and YEAR.  

-   String functions: LEN, LTRIM, RTRIM, and SUBSTRING.  
    - **Applies to:** SQL Server 2017 (14.x).  
      Beginning with SQL Server 2017 (14.x), the following built-in functions are also supported: TRIM, TRANSLATE, and CONCAT_WS.  

-   Identity functions: SCOPE_IDENTITY  

-   NULL functions: ISNULL  

-   Uniqueidentifier functions: NEWID and NEWSEQUENTIALID  

-   JSON functions  
    - **Applies to:** SQL Server 2017 (14.x).  
      Beginning with SQL Server 2017 (14.x), the JSON functions are supported in natively compiled modules.

-   Error functions: ERROR_LINE, ERROR_MESSAGE, ERROR_NUMBER, ERROR_PROCEDURE, ERROR_SEVERITY, and ERROR_STATE  

-   System Functions: @@rowcount. Statements inside natively compiled stored procedures update @@rowcount and you can use @@rowcount in a natively compiled stored procedure to determine the number of rows affected by the last statement executed within that natively compiled stored procedure. However, @@rowcount is reset to 0 at the start and at the end of the execution of a natively compiled stored procedure.  

-   Security functions: IS_MEMBER({'group' | 'role'}), IS_ROLEMEMBER ('role' [, 'database_principal']), IS_SRVROLEMEMBER ('role' [, 'login']), ORIGINAL_LOGIN(), SESSION_USER, CURRENT_USER, SUSER_ID(['login']), SUSER_SID(['login'] [, Param2]), SUSER_SNAME([server_user_sid]), SYSTEM_USER, SUSER_NAME, USER, USER_ID(['user']), USER_NAME([id]), CONTEXT_INFO().

-   Executions of native modules can be nested.

## Auditing

Procedure level auditing is supported in natively compiled stored procedures.  

 For more information about auditing, see [Create a Server Audit and Database Audit Specification](https://learn.microsoft.com/en-us/sql/relational-databases/security/auditing/create-a-server-audit-and-database-audit-specification).

## Table and Query Hints

The following are supported:  

-   INDEX, FORCESCAN, and FORCESEEK hints, either in table hints syntax or in [OPTION Clause &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/option-clause-transact-sql) of the query. For more information, see [Table Hints &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table).  

-   FORCE ORDER  

-   LOOP JOIN hint  

-   OPTIMIZE FOR  

 For more information, see [Query Hints &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query).
