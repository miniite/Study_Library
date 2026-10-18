---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/schema_evolution/01_Schema_evolution_components"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in Azure Databricks - Schema evolution components

[← overview](<_index.md>) · [Schema evolution support by connector →](<02_Schema_evolution_support_by_connec.md>) · section 1/6 of [Schema evolution in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Understand how Azure Databricks handles schema evolution across connectors, parsers, engines, and datasets, for new, renamed, dropped, and retyped columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks schema evolution involves four main component categories, each handling schema changes independently:

1. **Connectors**: Components that ingest data from external sources. These include Auto Loader, Kafka, Kinesis, and Lakeflow connectors.
2. **Format parsers**: Functions that decode raw formats, including `from_json`, `from_avro`, `from_xml`, and `from_protobuf`.
3. **Engines**: Processing engines that execute queries, including Structured Streaming.
4. **Datasets**: Streaming tables, materialized views, Delta tables, and views that persist and serve data.

![Schema evolution](<../../_media/schema_evolution_74a137_d25234.png>)

Each component in the data engineering architecture's schema evolution is independent. You are responsible for configuring schema evolution in individual components to achieve the desired behavior in your data processing flow.

For example, when using Auto Loader to ingest data into a Delta table, there are two persisted schemas: one is managed by Auto Loader in its schema location and the other is the schema of the target Delta table. In a stable state, those two are the same. When Auto Loader evolves its schema, based on incoming data, the Delta table must also evolve its schema, or the query fails. In that case, you can (a) update the target Delta table schema by enabling schema evolution or using a direct DDL command, or (b) do a full rewrite of the target Delta table.
