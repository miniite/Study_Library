---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_catalog_federation/05_Determine_whether_a_foreign_Snowfl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Snowflake catalog federation - Determine whether a foreign Snowflake table uses catalog or query federation

[← Catalog federation limitations](<04_Catalog_federation_limitations.md>) · [overview ↑](<_index.md>) · section 5/5 of [Enable Snowflake catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to enable Snowflake federation to use catalog federation to directly access Snowflake Managed Iceberg tables in cloud storage. Enable Unity Catalog to govern tables registered in Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Foreign Snowflake tables read using catalog federation display the **Iceberg** source format in Catalog Explorer. Iceberg tables read using query federation display the **Snowflake** source format in Catalog Explorer. Queries run against tables with both storage formats are executed using query federation, which uses Snowflake compute.

### Fallback mode

When you query a table in a federated Snowflake catalog, Databricks automatically tries to read the Iceberg table directly from cloud storage for optimal performance. If the table doesn't meet the criteria for direct access, Databricks falls back to federating the query to Snowflake using JDBC. The following table outlines the query resolution flow:

| Query resolution stage | Description |
| --- | --- |
| Catalog discovery | During query planning, Databricks Runtime checks with Unity Catalog and detects that the table resides in a Snowflake federated catalog. |
| Snowflake metadata resolution | Using the Unity Catalog connection, Databricks Runtime issues queries to Snowflake to:   - Verify that the target table is an Iceberg table. - Request the latest `metadata.json` path and table location. |
| Direct access attempt | If any of the following criteria fail, Databricks Runtime federates the query using the Snowflake JDBC driver. The table displays the **Snowflake** source format in Catalog Explorer.   - Tables with URI-incompatible locations, which contain special characters. - Tables with metadata location outside of the table location. - Tables with locations that have unsupported schemes. Only `s3`, `s3a`, `s3n`, `abfs`, `abfss`, `gs`, `r2`, `wasb`, and `wasbs` are supported.   If all criteria are met, Databricks Runtime checks the returned metadata and reads the Iceberg table directly from the object storage path. The table displays the **Iceberg** source format in Catalog Explorer. |

Queries against views are always federated to Snowflake over JDBC, whether the underlying table is an Iceberg table or a standard Snowflake table.

## Troubleshooting

### No schemas or tables appear in the federated catalog

If schemas or tables from your Snowflake database do not appear after setting up catalog federation, the most common cause is that the Snowflake role used in the connection lacks the necessary grants. Verify that the role has `USAGE` on the target database and schemas, and `SELECT` on the tables. See [Grant Snowflake permissions](#snowflake-permissions).
