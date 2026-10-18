---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sql_server_integration_services_support_for_i"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-integration-services-support-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server Integration Services Support for In-Memory OLTP

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-integration-services-support-for-in-memory-oltp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about using natively compiled stored procedures as source and destination components in a SQL Server Integration Services package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-integration-services-support-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sql-server-integration-services-support-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  You can use a memory-optimized table, a view referencing memory-optimized tables, or a natively compiled stored procedure as the source or destination for your SQL Server Integration Services (SSIS) package. You can use [ADO NET Source](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/ado-net-source), [OLE DB Source](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/ole-db-source), or [ODBC Source](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/odbc-source) in the data flow of an SSIS package and configure the source component to retrieve data from a memory-optimized table or a view, or specify a SQL statement to execute a natively compiled stored procedure. Similarly, you can use [ADO NET Destination](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/ado-net-destination), [OLE DB Destination](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/ole-db-destination), or [ODBC Destination](https://learn.microsoft.com/en-us/sql/integration-services/data-flow/odbc-destination) to load data into a memory-optimized table or a view, or specify a SQL statement to execute a natively compiled stored procedure.  
  
 You can configure the above mentioned source and destination components in an SSIS package to read from/write to memory-optimized tables and views in the same way as with other SQL Server tables and views. However, you need to be aware of the important points in the following section when using natively compiled stored procedures.  
  
## Invoking a natively compiled stored procedure from an SSIS Package  
 To invoke a natively compiled stored procedure from an SSIS package, we recommend that you use an ODBC Source or ODBC Destination with a SQL statement of the format: **\<procedure name>** without the **EXEC** keyword. If you use the EXEC keyword in the SQL statement, you will see an error message because the ODBC connection manager interprets the SQL command text as a Transact-SQL statement rather than a stored procedure and use cursors, which are not supported for execution of natively compiled stored procedures. The connection manager treats the SQL statement without the EXEC keyword as a stored procedure call and will not use a cursor.  
  
 You can also use ADO .NET Source and OLE DB Source to invoke a natively compiled stored procedure, but we recommend that you use ODBC Source. If you configure the ADO .NET Source to execute a natively compiled stored procedure, you will see an error message because the data provider for SQL Server (SqlClient), which the ADO .NET Source uses by default, does not support execution of natively compiled stored procedures. You can configure the ADO .NET Source to use the ODBC Data Provider, OLE DB Provider for SQL Server, or SQL Server Native Client. However, note that the ODBC Source performs better than ADO .NET Source with ODBC Data Provider.  
  
## Related content

- [Transact-SQL Support for In-Memory OLTP](<transact_sql_support_for_in_memory_oltp.md>)
