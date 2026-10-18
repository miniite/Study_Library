---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/bigquery/05_Materialization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Google BigQuery - Materialization

[← Create a foreign catalog](<04_Create_a_foreign_catalog.md>) · [Read BigQuery external tables →](<06_Read_BigQuery_external_tables.md>) · section 5/8 of [Run federated queries on Google BigQuery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to configure Lakehouse Federation to run federated queries on Google BigQuery data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery](https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unlike other federation connectors, the BigQuery connector uses the BigQuery Storage API instead of JDBC for improved performance. Azure Databricks can read from BigQuery directly from storage or using a materialized dataset. Direct reads offer better performance for large scans and support filter and projection pushdowns. Materialization pushes additional operations (limit, aggregates, joins, sorting) to BigQuery compute before streaming results to Azure Databricks.

Views and external tables are always materialized. All other reads use direct storage without materialization by default.

Consider enabling materialization if you need advanced pushdowns, are reading small result sets from large datasets, or are reading cross-region data. Materialization incurs additional BigQuery compute charges.

To force materialization for every query against a foreign catalog, select **Force materialization** in Catalog Explorer or set the `forceMaterialization` catalog option to `true`. You don't need to update individual queries.

The `forceMaterialization` catalog option is supported on the [required compute](#requirements), except that clusters must run Databricks Runtime 16.4 LTS or above.

To enable materialization for a single query, set the `materializationEnabled` option to `true` after the BigQuery table name:

```sql
SELECT * FROM <catalog-name>.<schema-name>.<table-name>
WITH ('materializationEnabled' 'true');
```

By default, a materialization data set is auto-provisioned when needed. You can specify a custom data set using the `materializationDataset` catalog option when creating or altering the foreign catalog. This is useful if the service account does not have permissions to create data sets or if you want to control where temporary materialization tables are stored. For example:

```sql
CREATE FOREIGN CATALOG my_catalog USING CONNECTION my_bq_connection
OPTIONS (materializationDataset 'my_materialization_dataset');
```

To update an existing catalog, run:

```sql
ALTER CATALOG my_catalog OPTIONS (materializationDataset 'my_materialization_dataset');
```
