---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_catalog_federation/03_Grant_permissions_to_access_federa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Snowflake catalog federation - Grant permissions to access federated tables

[← Set up catalog federation](<02_Set_up_catalog_federation.md>) · [Catalog federation limitations →](<04_Catalog_federation_limitations.md>) · section 3/5 of [Enable Snowflake catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to enable Snowflake federation to use catalog federation to directly access Snowflake Managed Iceberg tables in cloud storage. Enable Unity Catalog to govern tables registered in Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Users must set up the necessary permissions in Snowflake and Unity Catalog.

### Grant Snowflake permissions

The Snowflake role used in the connection must have sufficient privileges to read the databases, schemas, and tables you want to federate. Run the following SQL in Snowflake:

```sql
GRANT USAGE ON DATABASE <db> TO ROLE <role>;
GRANT USAGE ON SCHEMA <db>.<schema> TO ROLE <role>;
GRANT SELECT ON ALL TABLES IN SCHEMA <db>.<schema> TO ROLE <role>;
GRANT SELECT ON FUTURE TABLES IN SCHEMA <db>.<schema> TO ROLE <role>;
```

Replace:

- `<db>` - the name of the Snowflake database to federate (for example, `MY_DATABASE`).
- `<schema>` - the name of the schema within that database (for example, `MY_SCHEMA`).
- `<role>` - the Snowflake role specified in the connection credentials (for example, `MY_DATABRICKS_ROLE`).

Missing Snowflake grants are a common cause of schemas or tables not appearing in the federated catalog.

### Grant Unity Catalog permissions

After setting up catalog federation, users must have the appropriate Unity Catalog permissions to access federated tables:

- All users need `USE CATALOG` and `USE SCHEMA` permissions on the catalog and schema respectively.
- For Iceberg tables accessed via catalog federation, users need the `MODIFY` permission on the Unity Catalog federated table.
- To read from the federated table, users need the `SELECT` permission.

For more information about Unity Catalog privileges and how to grant them, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).
