---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Limitations

[← Step 4: Query the data source](<07_Step_4_Query_the_data_source.md>) · [Network connectivity →](<09_Network_connectivity.md>) · section 8/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Spark Data Source API

- URL and host cannot be included in the Spark Data Source API.
- `.option("databricks.connection", "<Connection_name>")` is required.
- Options defined in the connection cannot be used on the Data Source API in your code at query time.
- Only the options specified in the `externalOptionsAllowList` can be used by querying users.
- The memory limit for the JDBC driver is 400 MiB. Consider using a smaller `fetchSize` if the limit is reached.
- The Spark JDBC data source does not support arbitrary DML statements, such as `UPDATE` or `DELETE`, against the external database. It supports reading data and appending or overwriting entire tables, not row-level modifications.

### Support

- Spark data sources are not supported.
- Lakeflow pipelines is not supported.
- Connection dependency at creation: `java_dependencies` only support volume locations for JDBC driver JARs.
- Connection dependency at query: The connection user needs `READ` access to the volume where the JDBC driver JAR is located.
- On dedicated access mode (formerly single-user access mode), you must be an owner or a manager of the connection to use it.
- Foreign catalogs are not supported with JDBC connections.

### Authentication

- This connector supports Static Credential and OAuth Machine-to-Machine. It doesn't support Unity Catalog credentials or service credentials.

### SSL certificates

- `userProvidedServerCertificate` requires serverless compute or Databricks Runtime 19 and above.
- Provide one PEM-encoded certificate per connection. If the value contains more than one certificate, only the first one is loaded.
- The certificate value can be at most 10 KB.

### Networking

- The target database system and the Azure Databricks workspace cannot be in the same VNet.
