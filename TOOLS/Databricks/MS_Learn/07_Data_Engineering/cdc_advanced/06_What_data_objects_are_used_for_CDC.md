---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc_advanced/06_What_data_objects_are_used_for_CDC"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced AUTO CDC topics - What data objects are used for CDC processing in a pipeline?

[← Bitemporal AUTO CDC](<05_Bitemporal_AUTO_CDC.md>) · [overview ↑](<_index.md>) · section 6/6 of [Advanced AUTO CDC topics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Advanced AUTO CDC topics in Lakeflow pipelines, including editing and reading CDC-produced data, and understanding advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you declare the target table in the Hive metastore, two data structures are created:

- A view using the name assigned to the target table.
- An internal backing table used by the pipeline to manage CDC processing. This table is named by prepending `__apply_changes_storage_` to the target table name.

For example, if you declare a target table named `dp_cdc_target`, you see a view named `dp_cdc_target` and a table named `__apply_changes_storage_dp_cdc_target` in the metastore. Query the view to access the processed data. Do not modify the backing table directly.

Note

These data structures apply only to `AUTO CDC` processing, not `AUTO CDC FROM SNAPSHOT` processing. They also apply only to Hive metastore, not Unity Catalog.
