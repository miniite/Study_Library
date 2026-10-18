---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/16_Access_data_in_a_shared_table_or_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Access data in a shared table or volume - Apply row filters and column masks

[← Access data in a shared table or volume - Query a table using Apache Spark Structured Streaming](<15_Access_data_in_a_shared_table_or_v.md>) · [Read tables with deletion vectors or column mapping enabled →](<17_Read_tables_with_deletion_vectors.md>) · section 16/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To apply row filters and column masks on tables and foreign tables shared by your data provider, see [Manually apply row filters and column masks](<../../27_Unity_Catalog/manually_apply/_index.md>). You cannot apply columns masks to streaming tables or materialized views.
