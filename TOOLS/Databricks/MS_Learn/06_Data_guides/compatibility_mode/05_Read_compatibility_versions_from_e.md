---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/compatibility_mode/05_Read_compatibility_versions_from_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compatibility Mode - Read compatibility versions from external clients

[← Monitor data and metadata generation status](<04_Monitor_data_and_metadata_generati.md>) · [Reading compatibility versions from Iceberg REST catalog →](<06_Reading_compatibility_versions_fro.md>) · section 5/6 of [Compatibility Mode](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Use Compatibility Mode to read Unity Catalog managed tables, streaming tables, and materialized views from external Delta and Iceberg clients while maintaining optimal performance on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode](https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use any Delta Lake or Iceberg client to read data from compatibility versions. See below for examples for Amazon Athena and Snowflake (Delta reader).

### Amazon Athena

1. In the Athena Query Editor, create an external table with the specified location:

   ```sql
   CREATE EXTERNAL TABLE <table_name>
   LOCATION '<compatibility_location>'
   TBLPROPERTIES ('table_type' = 'DELTA')
   ```
2. Read the table:

   ```sql
   SELECT * FROM <table_name>
   ```

### Snowflake Delta Lake reader

1. Create storage integration to access the storage location (see [Snowflake documentation](https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration#step-2-create-the-iam-role-in-aws)).
2. Create an external table with Delta Lake format:

   ```sql
   CREATE OR REPLACE EXTERNAL TABLE <table_name>
   WITH LOCATION = @<my_location>
   FILE_FORMAT = (TYPE = PARQUET)
   TABLE_FORMAT = DELTA
   AUTO_REFRESH = false
   REFRESH_ON_CREATE = false;
   ```
3. Refresh the table (auto refresh is not supported for Delta Lake format in Snowflake):

   ```sql
   ALTER EXTERNAL TABLE <table_name> REFRESH;
   ```
4. Read the table:

   ```sql
   SELECT * FROM <table_name>;
   ```

## Reading compatibility versions from the Unity REST API

Tables with Compatibility Mode enabled can be read by name through the Unity REST API with special parameters. For streaming tables, set the following API parameter:

```
GET /api/2.1/unity-catalog/tables/{full_name}?read_streaming_table_as_managed=true
```

For materialized views, set the following API parameter:

```
GET /api/2.1/unity-catalog/tables/{full_name}?read_materialized_view_as_managed=true
```
