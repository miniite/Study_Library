---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/bigquery/06_Read_BigQuery_external_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Google BigQuery - Read BigQuery external tables

[← Materialization](<05_Materialization.md>) · [Supported pushdowns →](<07_Supported_pushdowns.md>) · section 6/8 of [Run federated queries on Google BigQuery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to configure Lakehouse Federation to run federated queries on Google BigQuery data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery](https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can query BigQuery external tables, including BigLake and cloud storage backed tables, directly from your workflow. These tables are automatically materialized before query execution, allowing full access to their contents without additional configuration.

### Supported external tables

BigLake and cloud storage external tables are supported.

- BigLake tables reference data stored in cloud storage and include fine-grained access control managed through BigQuery.
- Cloud storage external tables reference files directly using URIs.

When you query these tables, the system materializes the data so your query runs on built-in BigQuery storage for full SQL feature support and optimal performance.

For more information, see the BigQuery documentation for [BigLake tables](https://cloud.google.com/bigquery/docs/create-cloud-storage-table-biglake) and [Cloud Storage external tables](https://cloud.google.com/bigquery/docs/external-data-cloud-storage).
