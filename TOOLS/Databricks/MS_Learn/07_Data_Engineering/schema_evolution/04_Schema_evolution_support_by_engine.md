---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/schema_evolution/04_Schema_evolution_support_by_engine"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in Azure Databricks - Schema evolution support by engine

[← Schema evolution support by format parser](<03_Schema_evolution_support_by_format.md>) · [Schema evolution by dataset →](<05_Schema_evolution_by_dataset.md>) · section 4/6 of [Schema evolution in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Understand how Azure Databricks handles schema evolution across connectors, parsers, engines, and datasets, for new, renamed, dropped, and retyped columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Structured Streaming

A streaming query's schema is locked in during the planning phase, and all micro-batches reuse that plan without re-planning. If the source schema changes mid-execution, the query fails, and the user must restart the streaming query so Spark can re-plan against the new schema.

The dataset that the stream writes to must also support schema evolution.

- **New columns**: Supported. The query fails and you must restart the stream to resolve the schema mismatch.
- **Column renaming**: Supported. The query fails and you must restart the stream to resolve the schema mismatch.
- **Dropped columns**: Supported. The query fails and you must restart the stream to resolve the schema mismatch.
- **Type widening**: Supported. The query fails and you must restart the stream to resolve the schema mismatch.
- **Other type changes**: Supported. The query fails and you must restart the stream to resolve the schema mismatch.
