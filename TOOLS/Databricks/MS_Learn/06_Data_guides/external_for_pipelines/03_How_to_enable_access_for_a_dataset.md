---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_for_pipelines/03_How_to_enable_access_for_a_dataset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable external data access to streaming tables and materialized views - How to enable access for a dataset

[← Requirements](<02_Requirements.md>) · [Reading data from external clients →](<04_Reading_data_from_external_clients.md>) · section 3/5 of [Enable external data access to streaming tables and materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to configure pipeline-managed and standalone materialized views and streaming tables for access from external systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines](https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two steps to enable external access for a dataset.

1. Enable external metadata using either the pipeline configuration or a table property. The table-level setting takes precedence over the pipeline configuration when both are set and is supported for both pipeline-managed and standalone streaming table and materialized view.

   - **Pipeline configuration:** Set `pipelines.externalMetadata.enabled` to `true` to enable external metadata for all datasets in the pipeline. Standalone materialized views and streaming tables created with Databricks SQL do not have a pipeline configuration; use a table property instead.

     ### Pipeline settings UI

     In the pipeline settings, complete the following steps:

     1. Open your pipeline and click **Settings**.
     2. Under **Configuration**, add a key-value pair: **Key** `pipelines.externalMetadata.enabled`, **Value** `true`.
     3. Click **Save**.

     ### Pipeline configuration JSON

     In the `configuration` section of your pipeline JSON, add:

     ```json
     {
       "configuration": {
         "pipelines.externalMetadata.enabled": "true"
       }
     }
     ```
   - **Table property:** Add the following property to the streaming table or materialized view definition. For Lakeflow Connect Pipelines, see [Set Delta table properties](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/table-properties).

     ```sql
     CREATE OR REFRESH [MATERIALIZED VIEW | STREAMING TABLE] tbl_name
     TBLPROPERTIES('pipelines.externalMetadata.enabled' = 'true')
     ```

   After saving the configuration, run or restart the pipeline to apply the changes:

   - **Triggered pipelines**: Run the pipeline once.
   - **Continuous pipelines**: Stop and restart the pipeline.

   For standalone Databricks SQL objects, use `CREATE OR REPLACE MATERIALIZED VIEW` or `CREATE OR REFRESH STREAMING TABLE` with the table property. The create or refresh statement applies the property.
2. If you plan to read the dataset with a modern Iceberg client, add the following UniForm Iceberg V3 properties in addition to the external metadata property. For Lakeflow Connect Pipelines, see [Set Delta table properties](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/table-properties).

   | Property | Use |
   | --- | --- |
   | `'pipelines.externalMetadata.enabled' = 'true'` | Enable external access for the table. This table-level setting takes precedence over the pipeline configuration when both are set. |
   | `'delta.columnMapping.mode' = 'name'` | Column mapping is required for Iceberg. |
   | `'delta.enableRowTracking' = 'true'` | Enable row tracking for Iceberg reads. |
   | `'delta.universalFormat.enabledFormats' = 'iceberg'` | Enable Iceberg reads. |
   | `'delta.enableIcebergCompatV3' = 'true'` | Use Iceberg V3 for Iceberg reads. |

   ```sql
   CREATE OR REFRESH [MATERIALIZED VIEW | STREAMING TABLE] tbl_name
   TBLPROPERTIES(
     'delta.columnMapping.mode' = 'name',
     'delta.enableRowTracking' = 'true',
     'delta.enableIcebergCompatV3' = 'true',
     'delta.universalFormat.enabledFormats' = 'iceberg',
     'pipelines.externalMetadata.enabled' = 'true')
   ```

   For materialized views, you can use the equivalent `USING ICEBERG` syntax instead.

   ```sql
   CREATE OR REFRESH MATERIALIZED VIEW tbl_name USING ICEBERG
   ```

   For pipeline-managed datasets, use the pipeline update instructions above to apply the Iceberg properties. For standalone Databricks SQL objects, rerun the object definition with the updated properties. Use `CREATE OR REPLACE MATERIALIZED VIEW` for a materialized view or `CREATE OR REFRESH STREAMING TABLE` for a streaming table. To see the properties of your dataset, use the [`DESCRIBE DETAIL`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table#describe-detail) or [`DESCRIBE EXTENDED`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table) SQL statements.

## Troubleshooting external data access

If you think the external metadata is stale, a principal with the `MODIFY` privilege on the table can manually trigger the metadata update on shared cluster compute using Databricks Runtime 17.3 or above:

```sql
REPAIR TABLE <catalog>.<schema>.<table-name> SYNC METADATA;
```

You can check the presence of the Iceberg metadata in the Catalog Explorer UI on the table details page. Alternatively, run the following commands in the SQL editor or a Azure Databricks notebook:

```sql
DESCRIBE DETAIL <catalog>.<schema>.<table-name>;
DESCRIBE EXTENDED <catalog>.<schema>.<table-name>;
```

For a streaming table, compare the Iceberg metadata version with the latest streaming table version. Version comparison for materialized views is not available yet.
