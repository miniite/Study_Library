---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/13_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Limitations

[← Remarks](<12_Remarks.md>) · [Examples →](<14_Examples.md>) · section 13/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Since the data for an external table isn't under the direct management control of the Database Engine or Azure SQL Database, it can be changed or removed at any time by an external process. As a result, query results against an external table aren't guaranteed to be deterministic. The same query can return different results each time it runs against an external table. Similarly, a query might fail if the external data is moved or removed.

You can create multiple external tables that each reference different external data sources.

Only these Data Definition Language (DDL) statements are allowed on external tables:

- `CREATE TABLE` and `DROP TABLE`
- `CREATE STATISTICS` and `DROP STATISTICS`
- `CREATE VIEW` and `DROP VIEW`

Constructs and operations not supported:

- The `DEFAULT` constraint on external table columns.
- Data Manipulation Language (DML) operations of delete, insert, and update.

### Limitations with elastic query

- **Isolation semantics**: Access to data via an external table doesn't adhere to the isolation semantics within SQL Server. This means that querying an external table doesn't impose any locking or snapshot isolation. Therefore data return can change if the data in the external data source is changing. The same query can return different results each time it runs against an external table. Similarly, a query might fail if the external data is moved or removed.

- **Constructs and operations not supported**:

  - The `DEFAULT` constraint on external table columns.
  - Data Manipulation Language (DML) operations of delete, insert, and update.
  - [Dynamic data masking](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking) on external table columns.
  - Cursors aren't supported for external tables in Azure SQL Database.

- **Only literal predicates**: Only literal predicates defined in a query can be pushed down to the external data source. This is unlike linked servers and accessing where predicates determined during query execution can be used, that is, when used with a nested loop in a query plan. This often leads to the whole external table being copied locally and then joined.

  In the following example, if `External.Orders` is an external table and `Customer` is a local table, the query copies the entire external table locally because the predicate needed isn't known at compile time.

  ```sql
  SELECT Orders.OrderId, Orders.OrderTotal
  FROM External.Orders
  WHERE CustomerId IN (
      SELECT TOP 1 CustomerId
      FROM Customer
      WHERE CustomerName = 'MyCompany'
  );
  ```

- **No parallelism**: Use of external tables prevents use of parallelism in the query plan.

- **Executed as remote query**: External tables are implemented as remote query, so the estimated number of rows returned is generally 1000. There are other rules based on the type of predicate used to filter the external table. They are rules-based estimates rather than estimates based on the actual data in the external table. The optimizer doesn't access the remote data source to obtain a more accurate estimate.

- **Not supported for private endpoint**: External table queries aren't supported when connection to remote table is a private endpoint.
