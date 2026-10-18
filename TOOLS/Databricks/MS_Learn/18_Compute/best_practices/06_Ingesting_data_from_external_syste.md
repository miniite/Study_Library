---
id: "TOOLS/Databricks/MS_Learn/18_Compute/best_practices/06_Ingesting_data_from_external_syste"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for serverless compute - Ingesting data from external systems

[← Optimize streaming workloads](<05_Optimize_streaming_workloads.md>) · [overview ↑](<_index.md>) · section 6/6 of [Best practices for serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Best practices for serverless compute in Databricks, including performance mode selection, dependency management, networking, and cost monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Alternative strategies you can use for ingestion include:

- SQL-based building blocks like [COPY INTO](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/copy-into/) and [streaming tables](<../../07_Data_Engineering/streaming_tables.md>).

- Auto Loader to incrementally and efficiently processes new data files as they arrive in cloud storage. See [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).
- Data ingestion partner solutions. See [Connect to ingestion partners using Partner Connect](<../../24_Technology_partners/ingestion.md>).
- The add data UI to directly upload files. See [Create or modify a table using file upload](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table).

### Ingestion alternatives

When using serverless compute, you can also use the following features to query your data without moving it.

- If you want to limit data duplication or guarantee that you are querying the freshest possible data, Databricks recommends using OpenSharing. See [What is OpenSharing?](<../../10_Data_sharing/opensharing/_index.md>).
- For ad hoc reporting and proof-of-concept work, Lakehouse Federation enables you to query external databases directly from Azure Databricks without moving data, governed by Unity Catalog. See [Connect to external databases and catalogs](<../../06_Data_guides/query_federation.md>).

Try one or both of these features and see whether they satisfy your query performance requirements.

## Unsupported sinks

If a sink system is not supported as a direct write target from serverless compute, you can use the Unity Catalog Iceberg REST Catalog to enable that system to read directly from Azure Databricks tables. For example, Snowflake is not a supported serverless sink, but it can be configured as an Iceberg client to read tables managed by Unity Catalog.

This approach avoids duplicating data and keeps Unity Catalog as the governance layer for all reads. For supported clients and configuration steps, see [Access Azure Databricks tables from Apache Iceberg clients](<../../06_Data_guides/iceberg/_index.md>).

## Supported Spark configurations

To automate the configuration of Spark on serverless compute, Azure Databricks has removed support for manually setting most Spark configurations. To view a list of supported Spark configuration parameters, see [Configure Spark properties for serverless notebooks and jobs](<../../22_Apache_Spark/conf.md#serverless>).

Job runs on serverless compute will fail if you set an unsupported Spark configuration.

## Monitor the cost of serverless compute

There are multiple features you can use to help you monitor the cost of serverless compute:

- Use [serverless usage policies](<../../25_Administration/budget_policies.md>) to attribute your serverless compute usage.
- Use system tables to create dashboards, set up alerts, and perform ad hoc queries. See [Monitor the cost of serverless compute](<../../25_Administration/serverless_billing/_index.md>).
- Set up budget alerts in your account. See [Create and monitor budgets](<../../25_Administration/budgets/_index.md>).

- Import a pre-configured usage dashboard. See [Import a usage dashboard](<../../25_Administration/usage_533a61.md#dashboard>).
