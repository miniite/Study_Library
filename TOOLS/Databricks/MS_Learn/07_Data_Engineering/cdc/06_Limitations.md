---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The AUTO CDC APIs: Simplify change data capture with pipelines - Limitations

[← AUTO CDC FROM SNAPSHOT examples](<05_AUTO_CDC_FROM_SNAPSHOT_examples.md>) · [Additional resources →](<07_Additional_resources.md>) · section 6/7 of [The AUTO CDC APIs: Simplify change data capture with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Implement change data capture in Lakeflow pipelines with AUTO CDC and AUTO CDC FROM SNAPSHOT to build SCD Type 1 and 2 tables from change feeds or snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- The sequencing column must be a sortable data type. `NULL` sequencing values are not supported.
- To stream data from the target of an AUTO CDC process, read from its change feed. For details, see [Read a change data feed from an AUTO CDC target table](<../cdc_advanced/_index.md>).
