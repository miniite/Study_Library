---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/07_Step_4_Query_the_data_source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Step 4: Query the data source

[← Step 3: Grant the `USE` privilege](<06_Step_3_Grant_the_USE_privilege.md>) · [Limitations →](<08_Limitations.md>) · section 7/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Users with the `USE CONNECTION` privilege can query the data source using the JDBC connection through Spark or the remote queries SQL API. Users can add any Spark data source options that are supported by the JDBC driver and specified in the `externalOptionsAllowList` in the JDBC connection (for example, in this case: `'dbtable,query,partitionColumn,lowerBound,upperBound,numPartitions'`). To view the allowed options, run the following query:

```sql
DESCRIBE CONNECTION <JDBC-connection-name>;
```

Note

The `query` string runs in the source database's native SQL dialect, so quote any identifiers (database, schema, table, and column names) that contain special characters, spaces, or reserved words using that database's syntax. For example, use brackets `[...]` for SQL Server, double quotes `"..."` for PostgreSQL and Oracle, and backticks for MySQL.

### Python

```python
df = (
  spark.read.format('jdbc')
  .option('databricks.connection', '<JDBC-connection-name>')
  .option('query', 'select * from <table_name>') # query in source SQL language - Option specified by querying user
  .load()
)

df.display()
```

### SQL

```sql
SELECT * FROM
remote_query('<JDBC-connection-name>', query => 'SELECT * FROM <table>'); -- query in source SQL language - Option specified by querying user
```

For databases that require selecting the target database at query time, pass the `database` option. The following SQL Server example also quotes the schema and table names with brackets (`[...]`) to handle special characters and reserved words:

```sql
SELECT * FROM remote_query(
  '<JDBC-connection-name>',
  database => 'test-db',
  query => 'SELECT TOP 100 * FROM [dbo].[FactFinance]'
);
```

## Migration

To migrate from existing Spark Data Source API workloads, Databricks recommends doing the following:

- Remove the URL and credentials from the options in the Spark Data Source API.
- Add the `databricks.connection` in the options in the Spark Data Source API.
- Create a JDBC connection with the corresponding URL and credentials.
- In the connection, specify the options that should be static and should not be specified by querying users.
- In the connection's `externalOptionsAllowList`, specify the data source options that should be adjusted or modified by the users at query time in the Spark Data Source API code (for example, `'dbtable,query,partitionColumn,lowerBound,upperBound,numPartitions'`).
