---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/remote_queries/04_Use_the_remote_query_function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query external databases using the remote_query function - Use the `remote_query` function

[← Create a connection](<03_Create_a_connection.md>) · [Examples →](<05_Examples.md>) · section 4/6 of [Query external databases using the remote_query function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use the remote\_query table-valued function to run SQL queries directly on external databases using their native syntax.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries](https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `remote_query` function runs a query on the remote database and returns the results as a table that you can use in Databricks SQL queries.

### Syntax

```sql
SELECT * FROM remote_query(
  '<connection-name>',
  <option-key> => '<option-value>'
  [, <option-key> => '<option-value>' ...]
)
```

### Required parameters

- `connection-name`: The name of the Unity Catalog connection to use.

All other required parameters vary by connection type. See [Connector-specific options](#connector-specific-options) for details.

### Connector-specific options

The available options vary by connection type. The following tables describe the options for each connector.

#### MySQL, PostgreSQL, SQL Server, Redshift, and Teradata

| Parameter | Required | Description |
| --- | --- | --- |
| `database` | Yes | The database name on the remote system. |
| `query` | Yes (or `dbtable`) | A SQL query string to run on the remote database. Cannot be used with `dbtable`. |
| `dbtable` | Yes (or `query`) | The table name to query. Cannot be used with `query`. |
| `fetchsize` | No | The number of rows to fetch per round trip. Larger values can improve performance but use more memory. Default: 0 (use driver default). |
| `partitionColumn` | No | A column with uniformly distributed values to use for parallel data fetching. Must be used with `lowerBound`, `upperBound`, and `numPartitions`. Cannot be used with the `query` option. |
| `lowerBound` | No | The minimum value of the partition column. Must be used with `partitionColumn`, `upperBound`, and `numPartitions`. |
| `upperBound` | No | The maximum value of the partition column. Must be used with `partitionColumn`, `lowerBound`, and `numPartitions`. |
| `numPartitions` | No | The number of parallel connections to use for fetching data. Do not set this too high (hundreds). Must be used with `partitionColumn`, `lowerBound`, and `upperBound`. |

Note

When you use partition parameters, all four parameters (`partitionColumn`, `lowerBound`, `upperBound`, `numPartitions`) must be specified together, and you must use the `dbtable` option instead of `query`.

#### Oracle

| Parameter | Required | Description |
| --- | --- | --- |
| `service_name` | Yes | The Oracle service name (used instead of `database`). |
| `query` | Yes (or `dbtable`) | A SQL query string to run on the remote database. Cannot be used with `dbtable`. |
| `dbtable` | Yes (or `query`) | The table name to query. Cannot be used with `query`. |
| `fetchsize` | No | The number of rows to fetch per round trip. Larger values can improve performance but use more memory. Default: 0 (use driver default). |
| `partitionColumn` | No | A column with uniformly distributed values to use for parallel data fetching. Must be used with `lowerBound`, `upperBound`, and `numPartitions`. Cannot be used with the `query` option. |
| `lowerBound` | No | The minimum value of the partition column. Must be used with `partitionColumn`, `upperBound`, and `numPartitions`. |
| `upperBound` | No | The maximum value of the partition column. Must be used with `partitionColumn`, `lowerBound`, and `numPartitions`. |
| `numPartitions` | No | The number of parallel connections to use for fetching data. Do not set this too high (hundreds). Must be used with `partitionColumn`, `lowerBound`, and `upperBound`. |

Note

When you use partition parameters, all four parameters (`partitionColumn`, `lowerBound`, `upperBound`, `numPartitions`) must be specified together, and you must use the `dbtable` option instead of `query`.

#### Snowflake

| Parameter | Required | Description |
| --- | --- | --- |
| `database` | Yes | The database name in Snowflake. |
| `query` | Yes (or `dbtable`) | A SQL query string to run on the remote database. Cannot be used with `dbtable`. |
| `dbtable` | Yes (or `query`) | The table name to query (single-part name or multi-part name). Cannot be used with `query`. |
| `schema` | No | The schema name in Snowflake. Default: `public`. |
| `query_timeout` | No | The query timeout in seconds. Default: 0 (no timeout). |
| `partition_size_in_mb` | No | The expected partition size in megabytes for parallel data fetching. Default: 100 MB. |

#### BigQuery

| Parameter | Required | Description |
| --- | --- | --- |
| `query` | Yes (or `dbtable`) | A SQL query string to run on the remote database. Cannot be used with `dbtable`. |
| `dbtable` | Yes (or `query`) | The table name to query. Cannot be used with `query`. |
| `materializationDataset` | Yes if materialization of results is needed. Materialization is needed if `query` is specified and if `dbtable` points to a view. | The BigQuery dataset name where temporary tables are materialized. The default time-to-live (TTL) of temporary tables is 24 hours. |
| `materializationProject` | No | The BigQuery project ID for materialization. Defaults to the project specified in the connection. |
| `materializationEnabled` | No | Whether to enable materialization for queries. Set to `true` to query views. Default: `false` if `dbtable` is specified, `true` if `query` is specified. |
| `parentProject` | No | The parent project ID for billing purposes. |

Important

All BigQuery parameters are case-sensitive.

#### JDBC

JDBC connections are generic and can connect to any database with a JDBC driver. Databricks recommends using a JDBC connection only if your database is not supported by one of the other built-in connection types, because the built-in connection types offer better performance. Unlike the other built-in connection types, the JDBC connection type has no built-in set of allowed query-time options. To allow an option to be set at query time, the connection owner must add it to the `externalOptionsAllowList` parameter on the connection. If `externalOptionsAllowList` is not set, no options can be passed at query time.

Note

Options defined on the connection cannot be overridden at query time. The connection parameters `host`, `port`, `serverName`, `portNumber`, and `instanceName` can never be set at query time, regardless of `externalOptionsAllowList`. See [JDBC connection](<../jdbc_connection/_index.md>) for details.

### Additional pushdown control options

You can combine the `remote_query` function with Databricks SQL operations, and most of those operations can be pushed down as well. You can also control which Databricks SQL operations can be pushed down. These options apply to all connection types and are case-insensitive.

| Parameter | Default | Description |
| --- | --- | --- |
| `pushdown.limit.enabled` | `true` | Enable or disable pushing down `LIMIT` clauses to the remote database. |
| `pushdown.offset.enabled` | `true` | Enable or disable pushing down `OFFSET` clauses to the remote database. |
| `pushdown.filters.enabled` | `true` | Enable or disable pushing down `WHERE` filters to the remote database. |
| `pushdown.aggregates.enabled` | `true` | Enable or disable pushing down aggregate functions (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`) to the remote database. |
| `pushdown.sortLimit.enabled` | `true` | Enable or disable pushing down top-N queries (combination of `ORDER BY` and `LIMIT`) to the remote database. |

By default, all pushdowns are enabled. You can disable specific pushdowns if needed for troubleshooting or to work around compatibility issues with specific remote databases.

### Delegate access through views

You can delegate access to remote data without granting users direct `USE CONNECTION` privileges by wrapping the `remote_query` function in a view. This approach has the following benefits:

- **Simplified access control**: Grant `SELECT` privilege on the view instead of managing `USE CONNECTION` privileges.
- **Data security**: Control which columns and rows users can access by defining the view query.
- **Track lineage**: Track data access through view lineage rather than direct connection usage.

To delegate access through a view:

1. Create a view that calls the `remote_query` function:

   ```sql
   CREATE VIEW sales_data_view AS
   SELECT * FROM remote_query(
     'my_connection',
     database => 'sales_db',
     query => 'SELECT region, product, revenue FROM sales'
   );
   ```
2. Grant `SELECT` privilege on the view to users or groups:

   ```sql
   GRANT SELECT ON VIEW sales_data_view TO <user-or-group>;
   ```
3. Users can now query the view without needing the `USE CONNECTION` privilege:

   ```sql
   SELECT * FROM sales_data_view WHERE region = 'US';
   ```

Important

The view owner must have `USE CONNECTION` privilege on the connection. When users query the view, the connection access check is performed using the view owner's privileges, not the querying user's privileges.
