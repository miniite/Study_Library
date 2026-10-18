---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/schema_evolution/10_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in the state store - Limitations

[← Default values for fields added to state variable](<09_Default_values_for_fields_added_to.md>) · [overview ↑](<_index.md>) · section 10/10 of [Schema evolution in the state store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn about schema evolution for state variables with transformWithState in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table describes default limits for schema evolution changes:

| Description | Default limit | Spark configuration to override |
| --- | --- | --- |
| Schema evolutions for a state variable. Applying multiple schema changes in a query restart counts as a single schema evolution. | 16 | `spark.sql.streaming.stateStore.valueStateSchemaEvolutionThreshold` |
| Schema evolutions for the streaming query. Applying multiple schema changes in a query restart counts as a single schema evolution. | 128 | `spark.sql.streaming.stateStore.maxNumStateSchemaFiles` |

Consider the following details carefully when troubleshooting schema evolution for state variables:

- Some patterns are not supported for schema evolution. See  [Unsupported schema evolution patterns](#unsupported).
- Schema evolution has all requirements of `transformWithState` and requires the Avro encoding format. See [Requirements](#requirements).
- You must restart a streaming query to deploy code changes that result in schema evolution. See  [When does schema evolution occur?](#restart).
