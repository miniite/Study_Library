---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc_advanced"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced AUTO CDC topics

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced)

<!-- explainer:start -->
> **From Microsoft Learn** - Advanced AUTO CDC topics in Lakeflow pipelines, including editing and reading CDC-produced data, and understanding advanced configuration options.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc-advanced); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Beyond the basic `AUTO CDC` and `AUTO CDC FROM SNAPSHOT` APIs, you can run DML on target tables, read change data feeds from CDC targets, monitor processing metrics, apply partial updates, and track changes with bitemporal storage. For an introduction to the `AUTO CDC` APIs, see [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>).

## Sections (read in order)

1. [Add, change, or delete data in a target streaming table](<01_Add_change_or_delete_data_in_a_tar.md>)
2. [Read a change data feed from an AUTO CDC target table](<02_Read_a_change_data_feed_from_an_AU.md>)
3. [Read a change data feed from a materialized view](<03_Read_a_change_data_feed_from_a_mat.md>)
4. [Apply partial updates](<04_Apply_partial_updates.md>)
5. [Bitemporal AUTO CDC](<05_Bitemporal_AUTO_CDC.md>)
6. [What data objects are used for CDC processing in a pipeline?](<06_What_data_objects_are_used_for_CDC.md>)
