---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/streaming_table_schema_evolution/01_Supported_operations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update a streaming table schema with ALTER TABLE - Supported operations

[← overview](<_index.md>) · [Update your pipeline source code after the `ALTER` →](<02_Update_your_pipeline_source_code_a.md>) · section 1/5 of [Update a streaming table schema with ALTER TABLE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Use ALTER TABLE to add, drop, or rename columns and widen column types on a streaming table without a full refresh or a checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All operations require a pipeline that publishes to Unity Catalog. They also require [external metadata](#enable-external-metadata), except on managed tables created with `CREATE TABLE ... FLOW`. Some operations have additional requirements:

| Operation | Additional requirements |
| --- | --- |
| [ADD COLUMN](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-manage-column#add-column) | No additional requirements. |
| [DROP COLUMN](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-manage-column#drop-column) | [Column mapping mode `name`](#enable-column-mapping) |
| [RENAME COLUMN](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-manage-column#rename-column) | [Column mapping mode `name`](#enable-column-mapping) |
| [ALTER COLUMN ... TYPE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-manage-column#alter-column) | [Type widening](#enable-type-widening) |

### Enable external metadata

Column operations require external metadata on the pipeline that owns the streaming table. If it is not enabled, the command fails with an error. See [Enable external data access to streaming tables and materialized views](<../../06_Data_guides/external_for_pipelines/_index.md>).

Note

External metadata is not required for managed tables in pipelines created with the [`CREATE TABLE ... FLOW`](<../ldp_sql_ref_create_table_flow.md>) syntax.

Set `pipelines.externalMetadata.enabled` to `true` in the pipeline configuration:

```json
{
  "configuration": {
    "pipelines.externalMetadata.enabled": "true"
  }
}
```

To set this in the [Lakeflow Pipelines Editor](<../multi_file_editor/_index.md>), select the pipeline settings and add `pipelines.externalMetadata.enabled` with the value `true`.

Run one pipeline update after enabling it. `ALTER TABLE` column operations are available from then on.

### Enable column mapping

`DROP COLUMN` and `RENAME COLUMN` require column mapping mode `name`. Set it in the pipeline definition, which applies it on the next update:

```sql
CREATE OR REFRESH STREAMING TABLE orders
  TBLPROPERTIES ('delta.columnMapping.mode' = 'name')
  AS SELECT * FROM STREAM read_files('/Volumes/main/sales/raw');
```

Warning

Enabling column mapping is irreversible and raises the table's reader and writer protocol versions. Older Databricks Runtime versions and external readers might no longer be able to read the table. See [Schema evolution in Azure Databricks](<../schema_evolution/_index.md>).

### Enable type widening

`ALTER COLUMN ... TYPE` requires type widening. Without it, the statement fails instead of widening the column. Enable it for every table in the pipeline with the `pipelines.enableTypeWidening` configuration:

```json
{
  "configuration": {
    "pipelines.enableTypeWidening": "true"
  }
}
```

Or enable it for a single table with the `delta.enableTypeWidening` table property:

```sql
CREATE OR REFRESH STREAMING TABLE orders
  TBLPROPERTIES ('delta.enableTypeWidening' = 'true')
  AS SELECT * FROM STREAM read_files('/Volumes/main/sales/raw');
```

Tables with type widening enabled require Databricks Runtime 15.4 LTS or above to read. See [type widening in Lakeflow pipelines](<../../21_Tables/type_widening/06_Lakeflow_pipelines.md#lakeflow-pipelines>).
