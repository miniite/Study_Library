---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/remote_queries/06_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query external databases using the remote_query function - Troubleshooting

[← Examples](<05_Examples.md>) · [overview ↑](<_index.md>) · section 6/6 of [Query external databases using the remote_query function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to use the remote\_query table-valued function to run SQL queries directly on external databases using their native syntax.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries](https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Permission errors

If you receive a permission error, verify that:

1. You have the `USE CONNECTION` privilege on the connection or the `SELECT` privilege on a view that wraps the function.
2. The credentials in the connection have appropriate permissions on the remote database.

Example error:

```
PERMISSION_DENIED: User does not have USE CONNECTION on Connection 'my_connection'
```

Resolution:

```sql
GRANT USE CONNECTION ON CONNECTION my_connection TO <user-or-group>;
```

### Unsupported parameters

If you receive an error about unsupported parameters, check that you are using the correct parameters for your connection type. The error message lists the allowed parameters.

Example error:

```
REMOTE_QUERY_FUNCTION_UNSUPPORTED_CONNECTOR_PARAMETERS: The following parameters are not supported for connection type 'postgresql': 'materializationDataset'. Allowed parameters for this connection type are: 'database', 'query', 'dbtable', 'fetchsize', 'partitionColumn', 'lowerBound', 'upperBound', 'numPartitions'.
```

Resolution: Remove the unsupported parameter and use the correct parameters for your connection type.

### DML operations not supported

The `remote_query` function only supports read-only `SELECT` queries.

Example error:

```
DML_OPERATIONS_NOT_SUPPORTED_FOR_REMOTE_QUERY_FUNCTION: Data modification operations are not supported in remote_query function.
```

Resolution: Remove any INSERT, UPDATE, DELETE, or DDL statements from your query. Only use SELECT statements.

## Additional resources

- [What is query federation?](<../database_federation/_index.md>)
- [Manage connections for Lakehouse Federation](<../connections.md>)
- [Lakehouse Federation performance recommendations](<../performance_recommendations/_index.md>)
- [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>)
