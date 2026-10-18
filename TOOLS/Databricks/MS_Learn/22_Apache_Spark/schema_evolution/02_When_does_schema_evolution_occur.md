---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/schema_evolution/02_When_does_schema_evolution_occur"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in the state store - When does schema evolution occur?

[← What is schema evolution in the state store? + Requirements](<01_What_is_schema_evolution_in_the_st.md>) · [Type widening in the state store →](<03_Type_widening_in_the_state_store.md>) · section 2/10 of [Schema evolution in the state store](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn about schema evolution for state variables with transformWithState in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/stateful-applications/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Schema evolution in the state store results from updating the code that defines your stateful application. Because of this, the following statements apply:

- Schema evolution does not occur automatically as a result of schema changes in the source data for the query.
- Schema evolution occurs only when a new version of the application is deployed. Because only one version of a streaming query can run simultaneously, you must restart your streaming job to evolve the schema for state variables.
- Your code explicitly defines all state variables and sets the schema for all state variables.
  - In Scala, you use an `Encoder` to specify the schema for each variable.
  - In Python, you explicitly construct a schema as a `StructType`.

### Unsupported schema evolution patterns

The following schema evolution patterns are not supported:

- **Field renaming**: Renaming fields is not supported because fields are matched by name. Attempting to rename a field is handled by removing the field and adding a new field. This operation does not result in an error as removing and adding fields are allowed, but the values from the original field are not carried over to the new field.
- **May key renaming or type changes**: You cannot change the name or type of keys in map state variables.
- **Type narrowing** Type narrowing operations, also known as *downcasting*, are not supported. These operations might result in data loss. The following are examples of unsupported type narrowing operations:

  - `double` cannot be narrowed to `float`, `long`, or `int`
  - `float` cannot be narrowed to `long` or `int`
  - `long` cannot be narrowed to `int`
