---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/supported_features_for_natively_compiled_t_sq/02_Control_of_flow_language"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported Features for Natively Compiled T-SQL Modules - Control-of-flow language

[← Query Surface Area in Native Modules](<01_Query_Surface_Area_in_Native_Modul.md>) · [Built-in Functions in Natively Compiled Modules →](<03_Built_in_Functions_in_Natively_Com.md>) · section 2/4 of [Supported Features for Natively Compiled T-SQL Modules](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about T-SQL surface area and supported features in the body of natively compiled T-SQL modules, like stored procedures and scalar user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-features-for-natively-compiled-t-sql-modules); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following control-of-flow language constructs are supported.  

-   [IF...ELSE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/if-else-transact-sql)  

-   [WHILE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/while-transact-sql)  

-   [RETURN &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/return-transact-sql)  

-   [DECLARE @local_variable &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/declare-local-variable-transact-sql) can use all [Supported Data Types for In-Memory OLTP](<../supported_data_types_for_in_memory_oltp.md>), as well as memory-optimized table types. Variables can be declared as NULL or NOT NULL.  

-   [SET @local_variable &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/set-local-variable-transact-sql)  

-   [TRY...CATCH &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql)  

    - To achieve optimal performance, use a single TRY/CATCH block for an entire natively compiled T-SQL module.  

-   [THROW &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/throw-transact-sql)  

-   BEGIN ATOMIC (at the outer level of the stored procedure). For more detail see [Atomic Blocks](<../atomic_blocks_in_native_procedures.md>).

## Supported Operators

The following operators are supported.  

-   [Comparison Operators &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/comparison-operators-transact-sql) (for example, >, \<, >=, and <=)  

-   Unary operators (+, -).  

-   Binary operators (*, /, +, -, % (modulo)).  

    - The plus operator (+) is supported on both numbers and strings.  

-   Logical operators (AND, OR, NOT).  

-   Bitwise operators ~, &, |, and ^  

-   APPLY operator
    - **Applies to:** SQL Server 2017 (14.x).  
      Beginning with SQL Server 2017 (14.x), the APPLY operator is supported in natively compiled modules.
