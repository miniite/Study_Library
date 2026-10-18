---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_catalog_federation/04_Catalog_federation_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Snowflake catalog federation - Catalog federation limitations

[← Grant permissions to access federated tables](<03_Grant_permissions_to_access_federa.md>) · [Determine whether a foreign Snowflake table uses catalog or query federation →](<05_Determine_whether_a_foreign_Snowfl.md>) · section 4/5 of [Enable Snowflake catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to enable Snowflake federation to use catalog federation to directly access Snowflake Managed Iceberg tables in cloud storage. Enable Unity Catalog to govern tables registered in Snowflake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-catalog-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Running federated queries on Snowflake using catalog federation has the following limitations:

- Some iceberg tables can only be read using query federation:
  - Tables with URI-incompatible locations (which contain special characters).
  - Tables with metadata location outside of the table location.
  - Tables with locations that have unsupported schemes (only `s3`, `s3a`, `s3n`, `abfs`, `abfss`, `gs`, `r2`, `wasb`, and `wasbs` are supported).
- Foreign Iceberg tables accessed from external engines must be refreshed using `ALTER TABLE <table_name> REFRESH` to ensure read/write consistency between writes to the external catalog and reads by an external engine through Unity Catalog open APIs. See [REFRESH FOREIGN (CATALOG, SCHEMA, and TABLE)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-foreign).
- Tables with identical names, ignoring case, conflict. The first table to load is the one that appears.
- For Azure, Snowflake Iceberg tables can't be at the container's root location.

See [Limitations](<../../21_Tables/iceberg/_index.md>) for Iceberg related limitations.
