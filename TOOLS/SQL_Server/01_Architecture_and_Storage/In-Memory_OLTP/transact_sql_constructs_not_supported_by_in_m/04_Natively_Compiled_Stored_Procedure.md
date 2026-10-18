---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transact_sql_constructs_not_supported_by_in_m/04_Natively_Compiled_Stored_Procedure"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transact-SQL Constructs Not Supported by In-Memory OLTP - Natively Compiled Stored Procedures and User-Defined Functions

[← Indexes on Memory-Optimized Tables](<03_Indexes_on_Memory_Optimized_Tables.md>) · [Transactions that Access Memory-Optimized Tables →](<05_Transactions_that_Access_Memory_Op.md>) · section 4/5 of [Transact-SQL Constructs Not Supported by In-Memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn which Transact-SQL features are not supported for memory-optimized tables, natively compiled stored procedures, and user-defined functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transact-sql-constructs-not-supported-by-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the Transact-SQL features and keywords that can appear in the message text of an error involving natively compiled stored procedures and user-defined functions, as well as the corrective action to resolve the error.  
  
|Type|Feature|Resolution|  
|----------|-------------|----------------|  
|Feature|Inline table variables|Table types cannot be declared inline with variable declarations. Table types must be declared explicitly using a **CREATE TYPE** statement.|  
|Feature|Cursors|Cursors are not supported on or in natively compiled stored procedures.<br /><br /> When executing the procedure from the client, use RPC rather than the cursor API. With ODBC, avoid the Transact-SQL statement **EXECUTE**, instead specify the name of the procedure directly.<br /><br /> When executing the procedure from a Transact-SQL batch or another stored procedure, avoid using a cursor with the natively compiled stored procedure.<br /><br /> When creating a natively compiled stored procedure, rather than using a cursor, use set-based logic or a **WHILE** loop.|  
|Feature|Non-constant parameter defaults|When using default values with parameters on natively compiled stored procedures, the values must be constants. Remove any wildcards from the parameter declarations.|  
|Feature|EXTERNAL|CLR stored procedures cannot be natively compiled. Either remove the AS EXTERNAL clause or the NATIVE_COMPILATION option from the CREATE PROCEDURE statement.|  
|Feature|Numbered stored procedures|Natively compiled stored procedures cannot be numbered. Remove the **;**_number_ from the **CREATE PROCEDURE** statement.|  
|Feature|multi-row INSERT ... VALUES statements|Cannot insert multiple rows using the same **INSERT** statement in a natively compiled stored procedure. Create **INSERT** statements for each row.|  
|Feature|Common Table Expressions (CTEs)|Common table expressions (CTE) are not supported in natively compiled stored procedures. Rewrite the query.|  
|Feature|COMPUTE|The **COMPUTE** clause is not supported. Remove it from the query.|  
|Feature|SELECT INTO|The **INTO** clause is not supported with the **SELECT** statement. Rewrite the query as **INSERT INTO** _Table_ **SELECT**.|  
|Feature|incomplete insert column list|In general, in INSERT statements values must be specified for all columns in the table.<br /><br /> However, we do support DEFAULT constraints and IDENTITY(1,1) columns on memory optimized tables. These columns can be, and in the case of IDENTITY columns must be, omitted from the INSERT column list.|  
|Feature|*Function*|Some built-in functions are not supported in natively compiled stored procedures. Remove the rejected function from the stored procedure. For more information about supported built-in functions, see<br />[Supported Features for Natively Compiled T-SQL Modules](<../supported_features_for_natively_compiled_t_sq/_index.md>), or<br />[Natively Compiled Stored Procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>).|  
|Feature|CASE|**Applies to:** SQL Server 2014 (12.x) and SQL Server starting SQL Server 2016 (13.x)<br/>**CASE** expressions are not supported in queries inside natively compiled stored procedures. Create queries for each case. For more information, see [Implementing a CASE Expression in a Natively Compiled Stored Procedure](<../implementing_a_case_expression_in_a_natively.md>).<br/><br/>Azure SQL Database and SQL Server starting SQL Server 2017 (14.x) do support CASE expressions.|  
|Feature|INSERT EXECUTE|Remove the reference.|  
|Feature|EXECUTE|Supported only to execute natively compiled stored procedures and user-defined functions.|  
|Feature|user-defined aggregates|User-defined aggregate functions cannot be used in natively compiled stored procedures. Remove the reference to the function from the procedure.|  
|Feature|browse mode metadata|Natively compiled stored procedures do not support browse mode metadata. Make sure the session option **NO_BROWSETABLE** is set to OFF.|  
|Feature|DELETE with FROM clause|The **FROM** clause is not supported for **DELETE** statements with a table source in natively compiled stored procedures.<br /><br /> **DELETE** with the **FROM** clause is supported when it is used to indicate the table to delete from.|  
|Feature|UPDATE with FROM clause|The **FROM** clause is not supported for **UPDATE** statements in natively compiled stored procedures.| 
|Feature|temporary procedures|Temporary stored procedures cannot be natively compiled. Either create a permanent natively compiled stored procedure or a temporary interpreted Transact-SQL stored procedure.|  
|Isolation level|READ UNCOMMITTED|The isolation level READ UNCOMMITTED is not supported for natively compiled stored procedures. Use a supported isolation level, such as SNAPSHOT.|  
|Isolation level|READ COMMITTED|The isolation level READ COMMITTED is not supported for natively compiled stored procedures. Use a supported isolation level, such as SNAPSHOT.|  
|Feature|temporary tables|Tables in tempdb cannot be used in natively compiled stored procedures. Instead, use a table variable or a memory-optimized table with DURABILITY=SCHEMA_ONLY.|  
|Feature|DTC|Memory-optimized tables and natively compiled stored procedures cannot be accessed from distributed transactions. Use SQL transactions instead.|  
|Feature|EXECUTE WITH RECOMPILE|The option **WITH RECOMPILE** is not supported for natively compiled stored procedures.|  
|Feature|Execution from the dedicated administrator connection.|Natively compiled stored procedures cannot be executed from the dedicated admin connection (DAC). Use a regular connection instead.|  
|Operation|savepoint|Natively compiled stored procedures cannot be invoked from transactions that have an active savepoint. Remove the savepoint from the transaction.|  
|Operation|ALTER AUTHORIZATION|Changing the owner of an existing memory-optimized table or natively compiled stored procedure is not supported. Drop and recreate the table or procedure to change ownership.|  
|Operator|OPENROWSET|This operator is not supported. Remove **OPENROWSET** from the natively compiled stored procedure.|  
|Operator|OPENQUERY|This operator is not supported. Remove **OPENQUERY** from the natively compiled stored procedure.|  
|Operator|OPENDATASOURCE|This operator is not supported. Remove **OPENDATASOURCE** from the natively compiled stored procedure.|  
|Operator|OPENXML|This operator is not supported. Remove **OPENXML** from the natively compiled stored procedure.|  
|Operator|CONTAINSTABLE|This operator is not supported. Remove **CONTAINSTABLE** from the natively compiled stored procedure.|  
|Operator|FREETEXTTABLE|This operator is not supported. Remove **FREETEXTTABLE** from the natively compiled stored procedure.|  
|Feature|table-valued functions|Table-valued functions cannot be referenced from natively compiled stored procedures. One possible workaround for this restriction is to add the logic in the table-valued functions to the procedure body.|  
|Operator|CHANGETABLE|This operator is not supported. Remove **CHANGETABLE** from the natively compiled stored procedure.|  
|Operator|GOTO|This operator is not supported. Use other procedural constructs such as WHILE.|  
|Operator|OFFSET|This operator is not supported. Remove **OFFSET** from the natively compiled stored procedure.|  
|Operator|INTERSECT|This operator is not supported. Remove **INTERSECT** from the natively compiled stored procedure. In some cases an INNER JOIN can be used to obtain the same result.|  
|Operator|EXCEPT|This operator is not supported. Remove **EXCEPT** from the natively compiled stored procedure.|  
|Operator|APPLY|**Applies to:** SQL Server 2014 (12.x) and SQL Server starting SQL Server 2016 (13.x)<br/>This operator is not supported. Remove **APPLY** from the natively compiled stored procedure.<br/><br/>Azure SQL Database and SQL Server starting SQL Server 2017 (14.x) do support the APPLY operator in natively compiled modules.|  
|Operator|PIVOT|This operator is not supported. Remove **PIVOT** from the natively compiled stored procedure.|  
|Operator|UNPIVOT|This operator is not supported. Remove **UNPIVOT** from the natively compiled stored procedure.|  
|Operator|CONTAINS|This operator is not supported. Remove **CONTAINS** from the natively compiled stored procedure.|  
|Operator|FREETEXT|This operator is not supported. Remove **FREETEXT** from the natively compiled stored procedure.|  
|Operator|TSEQUAL|This operator is not supported. Remove **TSEQUAL** from the natively compiled stored procedure.|  
|Operator|LIKE|This operator is not supported. Remove **LIKE** from the natively compiled stored procedure.|  
|Operator|NEXT VALUE FOR|Sequences cannot be referenced inside natively compiled stored procedures. Obtain the value using interpreted Transact-SQL, and then pass it into the natively compiled stored procedure. For more information, see [Implementing IDENTITY in a Memory-Optimized Table](<../implementing_identity_in_a_memory_optimized_t.md>).|  
|Set option|*option*|SET options cannot be changed inside natively compiled stored procedures. Certain options can be set with the BEGIN ATOMIC statement. For more information, see the section on atomic blocks in [Natively Compiled Stored Procedures](<../a_guide_to_query_processing_for_memory_optimi/_index.md>).|  
|Operand|TABLESAMPLE|This operator is not supported. Remove **TABLESAMPLE** from the natively compiled stored procedure.|  
|Option|RECOMPILE|Natively compiled stored procedures are compiled at create time. Remove **RECOMPILE** from the procedure definition.<br /><br /> You can execute sp_recompile on a natively compiled stored procedure, which causes it to recompile on the next execution.|  
|Option|ENCRYPTION|This option is not supported. Remove **ENCRYPTION** from the procedure definition.|  
|Option|FOR REPLICATION|Natively compiled stored procedures cannot be created for replication. Removed **FOR REPLICATION** from the procedure definition.|  
|Option|FOR XML|This option is not supported. Remove **FOR XML** from the natively compiled stored procedure.|  
|Option|FOR BROWSE|This option is not supported. Remove **FOR BROWSE** from the natively compiled stored procedure.|  
|Join hint|HASH, MERGE|Natively compiled stored procedures only support nested-loops joins. Hash and merge joins are not supported. Remove the join hint.|  
|Query hint|*Query hint*|This query hint is not inside natively compiled stored procedures. For supported query hints see [Query Hints &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query).|  
|Option|PERCENT|This option is not supported with **TOP** clauses. Remove **PERCENT** from the query in the natively compiled stored procedure.|  
|Option|WITH TIES|**Applies to:** SQL Server 2014 (12.x) and SQL Server 2016 (13.x)<br/>This option is not supported with **TOP** clauses. Remove **WITH TIES** from the query in the natively compiled stored procedure.<br/><br/>Azure SQL Database and SQL Server starting SQL Server 2017 (14.x) do support **TOP WITH TIES**.|  
|Aggregate function|*Aggregate function*|Not all aggregate functions are supported. For more information about supported aggregate functions in natively compiled T-SQL modules, see [Supported Features for Natively Compiled T-SQL Modules](<../supported_features_for_natively_compiled_t_sq/_index.md>).|  
|Ranking function|*Ranking function*|Ranking functions are not supported in natively compiled stored procedures. Remove them from the procedure definition.|  
|Function|*Function*|This function is not supported. For more information about supported functions in natively compiled T-SQL modules, see [Supported Features for Natively Compiled T-SQL Modules](<../supported_features_for_natively_compiled_t_sq/_index.md>).|  
|Statement|*Statement*|This statement is not supported. For more information about supported functions in natively compiled T-SQL modules, see [Supported Features for Natively Compiled T-SQL Modules](<../supported_features_for_natively_compiled_t_sq/_index.md>).|  
|Feature|MIN and MAX used with binary and character strings|The aggregate functions **MIN** and **MAX** cannot be used for character and binary string values inside natively compiled stored procedures.|  
|Feature|GROUP BY ALL|ALL cannot be used with GROUP BY clauses in natively compiled stored procedures. Remove ALL from the GROUP BY clause.|  
|Feature|GROUP BY ()|Grouping by an empty list is not supported. Either remove the GROUP BY clause, or include columns in the grouping list.|  
|Feature|ROLLUP|**ROLLUP** cannot be used with **GROUP BY** clauses in natively compiled stored procedures. Remove **ROLLUP** from the procedure definition.|  
|Feature|CUBE|**CUBE** cannot be used with **GROUP BY** clauses in natively compiled stored procedures. Remove **CUBE** from the procedure definition.|  
|Feature|GROUPING SETS|**GROUPING SETS** cannot be used with **GROUP BY** clauses in natively compiled stored procedures. Remove **GROUPING SETS** from the procedure definition.|  
|Feature|BEGIN TRANSACTION, COMMIT TRANSACTION, and ROLLBACK TRANSACTION|Use ATOMIC blocks to control transactions and error handling. For more information, see [Atomic Blocks](<../atomic_blocks_in_native_procedures.md>).|  
|Feature|Inline table variable declarations.|Table variables must reference explicitly defined memory-optimized table types. You should create a memory-optimized table type and use that type for the variable declaration, rather than specifying the type inline.|  
|Feature|Disk-based tables|Disk-based tables cannot be accessed from natively compiled stored procedures. Remove references to disk-based tables from the natively compiled stored procedures. Or, migrate the disk-based table(s) to memory optimized.|  
|Feature|Views|Views cannot be accessed from natively compiled stored procedures. Instead of views, reference the underlying base tables.|  
|Feature|Table valued functions|**Applies to**: Azure SQL Database and SQL Server starting SQL Server 2016 (13.x)<br/>Multi-statement table-valued functions cannot be accessed from natively compiled T-SQL modules. Inline table-valued functions are supported, but must be created WITH NATIVE_COMPILATION.<br/><br/>**Applies to**: SQL Server 2014 (12.x)<br/>Table-valued functions cannot be referenced from natively compiled T-SQL modules.|  
|Option|PRINT|Remove reference|  
|Feature|DDL|No DDL is supported inside natively compiled T-SQL modules.|  
|Option|STATISTICS XML|Not supported. When you run a query, with STATISTICS XML enabled, the XML content is returned without the part for the natively compiled stored procedure.|
