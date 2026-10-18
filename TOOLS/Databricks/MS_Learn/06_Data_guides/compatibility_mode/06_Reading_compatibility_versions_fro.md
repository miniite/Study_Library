---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/compatibility_mode/06_Reading_compatibility_versions_fro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compatibility Mode - Reading compatibility versions from Iceberg REST catalog

[← Read compatibility versions from external clients](<05_Read_compatibility_versions_from_e.md>) · [overview ↑](<_index.md>) · section 6/6 of [Compatibility Mode](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Use Compatibility Mode to read Unity Catalog managed tables, streaming tables, and materialized views from external Delta and Iceberg clients while maintaining optimal performance on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode](https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tables with Compatibility Mode enabled can be read from any Iceberg client using the Iceberg REST catalog. Compatibility Mode works automatically for both Delta Lake and Iceberg table formats.

### Setup requirements

1. Enable external data access on the metastore.
2. Grant `EXTERNAL USE SCHEMA` privilege on the schema.
3. Create a Azure Databricks Personal Access Token (PAT).

### Apache Spark configuration

```bash
bin/spark-sql --packages org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:1.8.0,org.apache.iceberg:iceberg-azure-bundle:1.8.0 \
  --conf "spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions" \
  --conf spark.sql.catalog.catalog_name=org.apache.iceberg.spark.SparkCatalog \
  --conf spark.sql.catalog.catalog_name.type=rest \
  --conf spark.sql.catalog.catalog_name.uri=<workspace-url>/api/2.1/unity-catalog/iceberg-rest \
  --conf spark.sql.catalog.catalog_name.token=<PAT> \
  --conf spark.sql.catalog.catalog_name.warehouse=<uc-catalog-name>
```

For more information, see [Use Iceberg tables with Apache Spark](<../iceberg/03_Use_Iceberg_tables_with_Apache_Spa.md#use-iceberg-tables-with-apache-spark>).

### Snowflake configuration

Snowflake provides two options for accessing Compatibility Mode tables through the Iceberg REST catalog: via Snowflake's catalog-linked databases, or via external tables.

For both options, first configure a Snowflake catalog integration:

```sql
CREATE OR REPLACE CATALOG INTEGRATION <catalog-integration-name>
  CATALOG_SOURCE = ICEBERG_REST
  TABLE_FORMAT = ICEBERG
  CATALOG_NAMESPACE = '<uc-schema-name>'
  REST_CONFIG = (
    CATALOG_URI = '<workspace-url>/api/2.1/unity-catalog/iceberg-rest',
    WAREHOUSE = '<uc-catalog-name>'
  )
  REST_AUTHENTICATION = (
    TYPE = BEARER
    BEARER_TOKEN = '<token>'
  )
  ENABLED = TRUE;
```

Replace the following variables:

- `<catalog-integration-name>`: The name you want to assign the catalog registered to Snowflake.
- `<uc-schema-name>`: The name of the schema in Unity Catalog you need to access.
- `<uc-catalog-name>`: The name of the catalog in Unity Catalog you need to access.
- `<workspace-url>`: The Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>).
- `<token>`: PAT token for the principal configuring the integration.

#### Catalog-linked databases

Snowflake's [catalog-linked databases](https://docs.snowflake.com/en/user-guide/tables-iceberg-catalog-linked-database) automatically sync with Unity Catalog to detect schemas and Iceberg tables. This eliminates the need for manual metadata refresh.

After configuring a Snowflake catalog integration, refer to the [Snowflake documentation](https://docs.snowflake.com/en/user-guide/tables-iceberg-catalog-linked-database) to create a catalog-linked database to access your tables.

Note

Tables accessed through Compatibility Mode are read-only. Because catalog-linked databases are a Snowflake feature, Databricks recommends referring to the Snowflake documentation for supported operations on Azure Databricks streaming tables, materialized views, or managed tables with Compatibility Mode enabled.

#### External tables

Alternatively, you can create external tables after creating a Snowflake catalog integration. This approach requires manually refreshing metadata to see updates.

```sql
CREATE OR REPLACE ICEBERG TABLE my_table
  CATALOG = 'my_uc_int'
  CATALOG_TABLE_NAME = '<uc-st/mv-name>';
```

## Disable Compatibility Mode

To disable Compatibility Mode, unset the corresponding table property:

```sql
-- For UC managed tables
ALTER TABLE my_table UNSET TBLPROPERTIES('delta.universalFormat.enabledFormats')

-- For streaming tables and materialized views
CREATE OR REPLACE [STREAMING TABLE | MATERIALIZED VIEW] my_table
TBLPROPERTIES('delta.universalFormat.enabledFormats' = '')
```

Warning

Unsetting Compatibility Mode immediately stops data and metadata generation. After 7 days, the associated data and metadata will be deleted. Within this 7-day period, you can restore the data and metadata by re-enabling Compatibility Mode on the same table.

## Limitations

- **Read-only access**: The compatibility version is read-only. You cannot write to the compatibility version.
- **No RLS/CLS support**: You cannot enable Compatibility Mode on tables with Row-Level Security (RLS) or Column-Level Security (CLS).
- **No partition column renaming**: Partition column renaming is not supported on tables with Compatibility Mode enabled. Data column renaming is supported.
- **Limited table features**: The following capabilities are not available in the compatibility version:
  - Collation columns
  - Primary keys
  - Time Travel
  - Change data feed
  - Column names with special characters (will be renamed)
