---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/20_Read_shared_metric_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Read shared metric views

[← Read shared streaming tables and materialized views](<19_Read_shared_streaming_tables_and_m.md>) · [Use shared `FeatureSpecs` and models with automatic feature lookup →](<21_Use_shared_FeatureSpecs_and_models.md>) · section 20/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Reading shared metric views is the same as [reading shared views](#views), with these limitations:

- You can only query a shared metric view using serverless compute.
- You don't have access to the metric view definition or YAML.
- [Parameters](<../../27_Unity_Catalog/use_parameters.md>) on shared parameterized metric views are usable in queries, but they are not discoverable through metadata commands and APIs. To learn which parameters a shared metric view accepts, contact the data provider.
- You cannot query a metric view that references tables with row filters or column masks. Contact the data provider if you need access.
- You cannot query a metric view that references tables governed by [ABAC policies](<../../27_Unity_Catalog/abac.md>). Contact the data provider if you need access.

## Read shared Python UDFs

Reading shared Python UDFs is the same as [reading shared tables](#access-data). After you create a new catalog for the share or mount the share to an existing catalog, you can access and use the Python UDF.
