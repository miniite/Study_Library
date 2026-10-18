---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/schema_evolution/01_What_is_schema_evolution_in_the_st"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in the state store - What is schema evolution in the state store? + Requirements

[← overview](<_index.md>) · [When does schema evolution occur? →](<02_When_does_schema_evolution_occur.md>) · section 1/10 of [Schema evolution in the state store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn about schema evolution for state variables with transformWithState in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What is schema evolution in the state store?

Schema evolution refers to the ability of an application to handle changes to the schema of data.

Azure Databricks supports schema evolution in the RocksDB state store for Structured Streaming applications that use `transformWithState`.

Schema evolution provides flexibility for development and ease of maintenance. Use schema evolution to adapt the data model or data types in your state store without losing state information or requiring full reprocessing of historical data.

You must set the state store encoding format to Avro to use schema evolution. To set this for the current session, run the following:

```python
spark.conf.set("spark.sql.streaming.stateStore.encodingFormat", "avro")
```

Schema evolution is supported only for stateful operations that use `transformWithState` or `transformWithStateInPandas`. These operators and the related APIs and classes have the following requirements:

- Available in Databricks Runtime 16.2 and above.
- Standard access mode is supported for Python (`transformWithStateInPandas` and row-based `transformWithState`) in Databricks Runtime 16.3 and above, and for Scala (`transformWithState`) in Databricks Runtime 17.3 and above.
- RocksDB is the default state store provider in Databricks Runtime 17.3 and above. For Databricks Runtime versions below 17.3, you must configure the RocksDB state store provider. Databricks recommends enabling RocksDB as part of the compute configuration.

On Databricks Runtime versions below 17.3, enable the RocksDB state store provider for the current session by running the following:

```python
spark.conf.set("spark.sql.streaming.stateStore.providerClass", "org.apache.spark.sql.execution.streaming.state.RocksDBStateStoreProvider")
```

## Supported schema evolution patterns in the state store

Databricks supports the following schema evolution patterns for stateful Structured Streaming operations.

| Pattern | Description |
| --- | --- |
| [Type widening](#type-widening) | Change data types from more restrictive to less restrictive types. |
| [Adding fields](#add-fields) | Add new fields to the schema of existing state store variables. |
| [Removing fields](#remove-fields) | Remove existing fields from the schema or a state store variable. |
| [Reordering fields](#reorder-fields) | Reorder fields in a variable. |
| [Adding state variables](#add-variable) | Add a new state variable to an application. |
| [Removing state variables](#remove-variable) | Remove an existing state variable from an application. |
