---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stateful_applications/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a custom stateful application with transformWithState - Requirements

[← overview](<_index.md>) · [What is transformWithState? →](<02_What_is_transformWithState.md>) · section 1/9 of [Build a custom stateful application with transformWithState](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Build custom stateful streaming applications with transformWithState on Azure Databricks using state variables, timers, and TTL in Python and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `transformWithState` and `transformWithStateInPandas` operators have the following requirements:

- Available in Databricks Runtime 16.2 and above.
  - For real-time mode, use Databricks Runtime 17.3 LTS or above. See [Real-time mode concepts](<../concepts_8cc60e.md>).
  - For standard access mode, Python is available in Databricks Runtime 16.3 and above, and Scala is available in Databricks Runtime 17.3 and above.
- RocksDB is the default state store provider in Databricks Runtime 17.3 and above.
  - For Databricks Runtime 17.2 and below, you must configure the RocksDB state store provider. Databricks recommends enabling RocksDB in the Spark configuration.

    ```python
    spark.conf.set("spark.sql.streaming.stateStore.providerClass", "org.apache.spark.sql.execution.streaming.state.RocksDBStateStoreProvider")
    ```
