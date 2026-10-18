---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/12_Access_data_in_a_shared_table_or_v"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Access data in a shared table or volume - Read row tracking columns in shared tables

[← Access data in a shared table or volume - Read ABAC-secured data and apply ABAC policies](<11_Access_data_in_a_shared_table_or_v.md>) · [Access data in a shared table or volume - Load a shared model for inference →](<13_Access_data_in_a_shared_table_or_v.md>) · section 12/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If the data provider has enabled row tracking on a shared table, you can query the row tracking metadata columns. See [Row tracking in Azure Databricks](<../../21_Tables/row_tracking.md>) for a list of available columns.

How you access these columns depends on the type of table shared:

- **Tables shared with history and without partition filters**: You can query row tracking columns without restrictions.
- **Tables with partition filters or tables shared without history**: You must use Scala Spark and explicitly set the `responseFormat` option to `delta`.

  ```scala
  spark.read.option(“responseformat”, “delta”).table(“shared_table”).select(“_metadata.row_id”).show()
  ```
