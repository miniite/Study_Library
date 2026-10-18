---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/remote_queries/05_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query external databases using the remote_query function - Examples

[← Use the `remote_query` function](<04_Use_the_remote_query_function.md>) · [Troubleshooting →](<06_Troubleshooting.md>) · section 5/6 of [Query external databases using the remote_query function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use the remote\_query table-valued function to run SQL queries directly on external databases using their native syntax.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries](https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Basic query execution

Execute a query on a PostgreSQL database:

```sql
SELECT * FROM remote_query(
  'my_postgres_connection',
  database => 'sales_db',
  query => 'SELECT * FROM orders WHERE order_date > CURRENT_DATE - INTERVAL \'30 days\''
);
```

### Query a specific table

Query a MySQL table directly:

```sql
SELECT * FROM remote_query(
  'my_mysql_connection',
  database => 'inventory',
  dbtable => 'my_schema.products'
);
```

### Oracle with service name

Query an Oracle database:

```sql
SELECT * FROM remote_query(
  'my_oracle_connection',
  service_name => 'ORCL',
  query => 'SELECT * FROM customers WHERE ROWNUM <= 1000'
);
```

### BigQuery query

Query Google BigQuery:

```sql
SELECT * FROM remote_query(
  'my_bigquery_connection',
  materializationDataset => 'analytics',
  query => 'SELECT * FROM `project.dataset.table` WHERE created_date > DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)'
);
```

### Snowflake query

Query Snowflake:

```sql
SELECT * FROM remote_query(
  'my_snowflake_connection',
  database => 'ANALYTICS_DB',
  query => 'SELECT * FROM SALES WHERE SALE_DATE >= DATEADD(day, -30, CURRENT_DATE())'
);
```

### JDBC query

Query a database using a JDBC connection:

```sql
SELECT * FROM remote_query(
  'my_jdbc_connection',
  query => 'SELECT * FROM customers WHERE active = 1'
);
```

### Performance tuning with partitioning

Fetch data in parallel from a SQL Server table:

```sql
SELECT * FROM remote_query(
  'my_sqlserver_connection',
  database => 'sales',
  dbtable => 'transactions',
  partitionColumn => 'transaction_id',
  lowerBound => '0',
  upperBound => '1000000',
  numPartitions => '10',
  fetchsize => '1000'
);
```

### Combine with Databricks SQL operations

Apply additional filters and transformations:

```sql
SELECT customer_id, SUM(amount) as total_amount
FROM remote_query(
  'my_postgres_connection',
  database => 'orders_db',
  query => 'SELECT customer_id, amount, order_date FROM orders'
)
WHERE order_date >= '2025-01-01'
GROUP BY customer_id
HAVING total_amount > 1000
ORDER BY total_amount DESC
LIMIT 100;
```

### Create a view for delegated access

Create a view that wraps the `remote_query` function. Users with `SELECT` privilege on the view can query the data without needing `USE CONNECTION` privilege on the underlying connection:

```sql
CREATE VIEW sales_summary AS
SELECT * FROM remote_query(
  'my_mysql_connection',
  database => 'sales',
  query => 'SELECT region, product, SUM(revenue) as total_revenue FROM sales_data GROUP BY region, product'
);

GRANT SELECT ON VIEW sales_summary TO <user-or-group>;
```

### Control pushdown behavior

When you use the `remote_query` function, Databricks can push down additional operations to the remote database beyond the query you specify. This feature is useful when you query a view that uses the `remote_query` function.

The following operations can be pushed down:

- **Filters**: `WHERE` clauses applied to the result of the remote query
- **Projections**: Column selection (`SELECT` specific columns)
- **Limit**: `LIMIT` clauses to restrict the number of rows returned
- **Offset**: `OFFSET` clauses to skip rows
- **Aggregates**: Aggregation functions like `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`
- **Top-N**: Combination of `ORDER BY` and `LIMIT` for top/bottom N queries

Pushdown support varies by data source. See the documentation for your specific connection type for details.

Disable specific pushdowns for troubleshooting or compatibility:

```sql
SELECT * FROM remote_query(
  'my_postgres_connection',
  database => 'analytics',
  query => 'SELECT * FROM complex_view',
  `pushdown.aggregates.enabled` => 'false',
  `pushdown.filters.enabled` => 'false'
);
```

## Limitations

- **Read-only operations**: The `remote_query` function only supports `SELECT` queries. Data modification operations (INSERT, UPDATE, DELETE, MERGE), DDL operations (CREATE, DROP, ALTER) and stored procedures are not supported.
- **Query validation**: The query you provide is executed directly on the remote database. Databricks validates that the query is read-only by performing schema inspection, but syntax and semantic validation are performed by the remote database.
