---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/bind_a_database_with_memory_optimized_tables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bind a Database with Memory-Optimized Tables to a Resource Pool

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a separate resource pool to manage memory consumption for a SQL Server database with memory-optimized tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/bind-a-database-with-memory-optimized-tables-to-a-resource-pool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  A resource pool represents a subset of physical resources that can be governed. By default, SQL Server databases are bound to and consume the resources of the default resource pool. To protect SQL Server from having its resources consumed by one or more memory-optimized tables, and to prevent other memory users from consuming memory needed by memory-optimized tables, you should create a separate resource pool to manage memory consumption for the database with memory-optimized tables.  
  
 A database can be bound on only one resource pool. However, you can bind multiple databases to the same pool. SQL Server allows binding a database without memory-optimized tables to a resource pool but it has no effect. You may want to bind a database to a named resource pool if, in future, you may want to create memory-optimized tables in the database.  
  
 Before you can bind a database to a resource pool both the database and the resource pool must exist. The binding takes effect the next time the database is brought online. See [Database States](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-states) for more information.  
  
 For information about resource pools, see [Resource Governor Resource Pool](<../../../08_Operations/Resource_Governor/resource_governor_resource_pool/_index.md>).

## Sections (read in order)

1. [Steps to bind a database to a resource pool](<01_Steps_to_bind_a_database_to_a_reso.md>)
2. [Create the database and resource pool](<02_Create_the_database_and_resource_p.md>)
3. [Change MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT on an existing pool](<03_Change_MIN_MEMORY_PERCENT_and_MAX.md>)
4. [Percent of memory available for memory-optimized tables and indexes](<04_Percent_of_memory_available_for_me.md>)
5. [Related content](<05_Related_content.md>)
