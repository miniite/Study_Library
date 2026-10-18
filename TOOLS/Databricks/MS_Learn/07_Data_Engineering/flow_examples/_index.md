---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flow_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use flows in Lakeflow pipelines

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples)

<!-- explainer:start -->
> **From Microsoft Learn** - Use flows in Lakeflow pipelines: create default and explicit flows, write to a streaming table from multiple sources, backfill data, and replace UNION queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples](https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Flows in a Lakeflow pipeline move data into a streaming table or materialized view. The following examples show how to define default flows, define a flow separately from its target, write to a streaming table from multiple Kafka topics, run a one-time backfill, and replace `UNION` queries with append flow processing.

For an overview of flows, see [Load and process data incrementally with Lakeflow pipeline flows](<../flows.md>).

## Sections (read in order)

1. [Example: Create a default flow](<01_Example_Create_a_default_flow.md>)
2. [Example: Define a flow separately from its target](<02_Example_Define_a_flow_separately_f.md>)
3. [Example: Write to a streaming table from multiple Kafka topics](<03_Example_Write_to_a_streaming_table.md>)
4. [Example: Run a one-time data backfill](<04_Example_Run_a_one_time_data_backfi.md>)
5. [Example: Use append flow processing instead of `UNION`](<05_Example_Use_append_flow_processing.md>)
6. [Example: Use `transformWithState` to monitor sensor heartbeats](<06_Example_Use_transformWithState_to.md>)
