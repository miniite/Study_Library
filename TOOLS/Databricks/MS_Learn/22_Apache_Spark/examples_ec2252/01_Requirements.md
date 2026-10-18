---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/examples_ec2252/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Example stateful applications - Requirements

[← overview](<_index.md>) · [Slowly changing dimension (SCD) type 1 →](<02_Slowly_changing_dimension_SCD_type.md>) · section 1/6 of [Example stateful applications](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - See examples of using transformWithState to implement custom stateful streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `transformWithState` operator and the related APIs and classes have the following requirements:

- Available in Databricks Runtime 16.2 and above.
- Standard access mode is supported for Python (`transformWithStateInPandas` and row-based `transformWithState`) in Databricks Runtime 16.3 and above, and for Scala (`transformWithState`) in Databricks Runtime 17.3 and above.
- RocksDB is the default state store provider in Databricks Runtime 17.3 and above. For Databricks Runtime versions below 17.3, you must configure the RocksDB state store provider. Databricks recommends enabling RocksDB as part of the compute configuration.

Note

On Databricks Runtime versions below 17.3, enable the RocksDB state store provider for the current session by running the following:

```python
spark.conf.set("spark.sql.streaming.stateStore.providerClass", "org.apache.spark.sql.execution.streaming.state.RocksDBStateStoreProvider")
```
