---
id: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer/query_processing_architecture_guide/31_Distributed_query_architecture"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Query_Optimizer"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query processing architecture guide - Distributed query architecture

[← Parallel query processing - Parallel index operations](<30_Parallel_query_processing_Parallel.md>) · [Query processing on partitioned tables and indexes →](<32_Query_processing_on_partitioned_ta.md>) · section 31/37 of [Query processing architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/37)** - How the SQL Server Database Engine processes queries and optimizes query reuse through execution plan caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Database Engine supports two methods for referencing heterogeneous OLE DB data sources in T-SQL statements:

- Linked server names

  Use the system stored procedures `sp_addlinkedserver` and `sp_addlinkedsrvlogin` to give a server name to an OLE DB data source. You can reference objects in these linked servers in T-SQL statements with four-part names. For example, if a linked server name of `DeptSQLSrvr` is defined against another instance of SQL Server, the following statement references a table on that server:

  ```sql
  SELECT JobTitle,
         HireDate
  FROM DeptSQLSrvr.AdventureWorks2025.HumanResources.Employee;
  ```

  You can also specify the linked server name in an `OPENQUERY` statement to open a rowset from the OLE DB data source. You can then reference this rowset like a table in T-SQL statements.

- Ad hoc connector names

  For infrequent references to a data source, specify the `OPENROWSET` or `OPENDATASOURCE` functions with the information needed to connect to the linked server. You can then reference the rowset the same way you reference a table in T-SQL statements:

  ```sql
  SELECT a.*
  FROM OPENROWSET (
      'Microsoft.Jet.OLEDB.4.0',
      'MSOffice\Access\Samples\Northwind.mdb';
      'Admin';
      '',
      Employees
  ) AS a;
  ```

The Database Engine uses OLE DB to communicate between the relational engine and the storage engine. The relational engine breaks down each T-SQL statement into a series of operations on basic OLE DB rowsets that the storage engine opens from the base tables. This process means the relational engine can also open basic OLE DB rowsets on any OLE DB data source.

![Diagram of OLE DB storage.](<../../../_media/oledb_storage_a8d8a4.png>)

The relational engine uses the OLE DB application programming interface (API) to open the rowsets on linked servers, fetch the rows, and manage transactions.

For each OLE DB data source you access as a linked server, the server running SQL Server must have an OLE DB provider. The set of T-SQL operations that you can use against a specific OLE DB data source depends on the capabilities of the OLE DB provider.

For each instance of SQL Server, members of the **sysadmin** fixed server role can enable or disable the use of ad hoc connector names for an OLE DB provider by using the SQL Server `DisallowAdhocAccess` property. When you enable ad hoc access, any user logged on to that instance can execute T-SQL statements containing ad hoc connector names, referencing any data source on the network that the OLE DB provider can access. To control access to data sources, members of the **sysadmin** fixed server role can disable ad hoc access for that OLE DB provider, thereby limiting users to only those data sources referenced by linked server names defined by the administrators. By default, ad hoc access is enabled for the SQL Server OLE DB provider, and disabled for all other OLE DB providers.

Distributed queries can allow users to access another data source (for example, files, non-relational data sources such as Active Directory, and so on) by using the security context of the Windows account under which the SQL Server service is running. SQL Server impersonates the login appropriately for Windows logins. However, that impersonation isn't possible for SQL Server logins. This limitation can potentially allow a distributed query user to access another data source for which they don't have permissions, but the account under which the SQL Server service is running does have permissions. Use `sp_addlinkedsrvlogin` to define the specific logins that are authorized to access the corresponding linked server. This control isn't available for ad hoc names, so use caution when enabling an OLE DB provider for ad hoc access.

When possible, the Database Engine pushes relational operations such as joins, restrictions, projections, sorts, and group by operations to the OLE DB data source. The Database Engine doesn't default to scanning the base table into SQL Server and performing the relational operations itself. The Database Engine queries the OLE DB provider to determine the level of SQL grammar it supports, and, based on that information, pushes as many relational operations as possible to the provider.

The Database Engine specifies a mechanism for an OLE DB provider to return statistics indicating how key values are distributed within the OLE DB data source. This mechanism lets the Database Engine Query Optimizer better analyze the pattern of data in the data source against the requirements of each T-SQL statement, increasing the ability of the Query Optimizer to generate optimal execution plans.

<a id="query-processing-enhancements-on-partitioned-tables-and-indexes"></a>
