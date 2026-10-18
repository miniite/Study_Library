---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/accessing_memory_optimized_tables_using_inter"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/accessing-memory-optimized-tables-using-interpreted-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Accessing Memory-Optimized Tables Using Interpreted Transact-SQL

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/accessing-memory-optimized-tables-using-interpreted-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about accessing memory-optimized tables using interpreted Transact-SQL (Transact-SQL batches or stored procedures in SQL Server).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/accessing-memory-optimized-tables-using-interpreted-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/accessing-memory-optimized-tables-using-interpreted-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

 With only a few exceptions, you can access memory-optimized tables using any Transact-SQL query or DML operation (select, insert, update, or delete), ad hoc batches, and SQL modules such as stored procedures, table-value functions, triggers, and views.  
  
Interpreted Transact-SQL refers to Transact-SQL batches or stored procedures other than a natively compiled stored procedure. Interpreted Transact-SQL access to memory-optimized tables is referred to as interop access.  

Starting with SQL Server 2016 (13.x), queries in interpreted Transact-SQL can scan memory-optimized tables in parallel, instead of just in serial mode.

Memory-optimized tables can also be accessed using a natively compiled stored procedure. Natively compiled stored procedures are recommended for performance-critical OLTP operations.  
  
Interpreted Transact-SQL access is recommended for these scenarios:  
  
- Ad hoc queries and administrative tasks.  
  
- Reporting queries, which typically use constructs not available in natively compiled stored procedures (such as *window* functions, sometimes referred to as [OVER](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql) functions).  
  
- To migrate performance-critical parts of your application to memory-optimized tables, with minimal (or no) application code changes. You can potentially see performance improvements from migrating tables. If you then migrate stored procedures to natively compiled stored procedures, you may see further performance improvement.  
  
- When a Transact-SQL statement is not available for natively compiled stored procedures.  
  
However, the following Transact-SQL constructs are not supported in interpreted Transact-SQL stored procedures that access data in a memory-optimized table.  
  
|Area|Unsupported|  
|----------|-----------------|  
|Access to tables|TRUNCATE TABLE<br /><br /> MERGE (memory-optimized table as target)<br /><br /> Dynamic and keyset cursors (these automatically degrade to static).<br /><br /> Access from CLR modules, using the context connection.<br /><br /> Referencing a memory-optimized table from an indexed view.|  
|Cross-database|Cross-database queries<br /><br /> Cross-database transactions<br /><br /> Linked servers|  
  
## Table Hints

For more information about table hints, see. [Table Hints &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table). The SNAPSHOT was added to support In-Memory OLTP.  
  
The following table hints are not supported when accessing a memory-optimized table using interpreted Transact-SQL.  

    :::column:::
        HOLDLOCK

        PAGLOCK

        READUNCOMMITTED

        TABLOCKXX
    :::column-end:::
    :::column:::
        IGNORE_CONSTRAINTS

        READCOMMITTED

        ROWLOCK

        UPDLOCK
    :::column-end:::
    :::column:::
        IGNORE_TRIGGERS

        READCOMMITTEDLOCK

        SPATIAL_WINDOW_MAX_CELLS = *integer*

        XLOCK
    :::column-end:::
    :::column:::
        NOWAIT

        READPAST

        TABLOCK
    :::column-end:::

When accessing a memory-optimized table from an explicit or implicit transaction using interpreted Transact-SQL, you must do at least one of the following:  
  
- Specify  an [isolation level table hint](<transactions_with_memory_optimized_tables/_index.md>) such as SNAPSHOT, REPEATABLEREAD, or SERIALIZABLE.  
  
- Set the database option [MEMORY_OPTIMIZED_ELEVATE_TO_SNAPSHOT](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options) to ON.  
  
An isolation level table hint is not required for memory-optimized tables accessed by queries running in [auto-commit mode](https://learn.microsoft.com/en-us/sql/odbc/reference/develop-app/auto-commit-mode).  
  
## Related content

- [Transact-SQL Support for In-Memory OLTP](<transact_sql_support_for_in_memory_oltp.md>)
- [Plan your adoption of In-Memory OLTP Features in SQL Server](<plan_your_adoption_of_in_memory_oltp_features/_index.md>)
