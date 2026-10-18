---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/examples_ec2252/06_Top_K_computation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Example stateful applications - Top-K computation

[← Custom stream-stream join using `transformWithState`](<05_Custom_stream_stream_join_using_tr.md>) · [overview ↑](<_index.md>) · section 6/6 of [Example stateful applications](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - See examples of using transformWithState to implement custom stateful streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example uses a `ListState` with a priority queue to maintain and update the top K elements in a stream for each group key in near real-time.

#### Top-K Python

[Get notebook](https://docs.databricks.com/notebooks/source/streaming/tws-topk-python.html)

#### Top-K Scala

[Get notebook](https://docs.databricks.com/notebooks/source/streaming/tws-topk-scala.html)
