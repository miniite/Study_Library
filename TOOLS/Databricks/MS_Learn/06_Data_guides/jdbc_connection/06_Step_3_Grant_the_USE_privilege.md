---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/jdbc_connection/06_Step_3_Grant_the_USE_privilege"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# JDBC connection - Step 3: Grant the `USE` privilege

[← Step 2: Create a JDBC connection](<05_Step_2_Create_a_JDBC_connection.md>) · [Step 4: Query the data source →](<07_Step_4_Query_the_data_source.md>) · section 6/10 of [JDBC connection](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how to connect to external databases using JDBC with Unity Catalog connections, including driver installation, query options, and migration guidance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection](https://learn.microsoft.com/en-us/azure/databricks/connect/jdbc-connection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Grant the `USE` privilege on the connection to the users:

```sql
GRANT USE CONNECTION ON CONNECTION <connection-name> TO <user-name>;
```

For information about managing existing connections, see [Manage connections for Lakehouse Federation](<../connections.md>).
