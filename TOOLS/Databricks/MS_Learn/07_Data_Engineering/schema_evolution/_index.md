---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/schema_evolution"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in Azure Databricks

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how Azure Databricks handles schema evolution across connectors, parsers, engines, and datasets, for new, renamed, dropped, and retyped columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Schema evolution* refers to a system's ability to adapt to changes in the structure of data over time. These changes are common when working with semi-structured data, event streams, or third-party sources where new fields are added, data types shift, or nested structures evolve.

Common changes include:

- **New columns**: Additional fields not previously defined, sometimes with a custom backfill value.
- **Column renaming**: Changing a column name, for example, from `name` to `full_name`.
- **Dropped columns**: Removing columns from the table schema.
- **Type widening**: Changing a column's type to a broader one. For example, an `INT` field becoming `DOUBLE`.
- **Other type changes**: Changing a column's type. For example, an `INT` field becoming `STRING`.

Supporting schema evolution is critical for building resilient, long-running pipelines that can accommodate changing data without frequent manual updates.

## Sections (read in order)

1. [Schema evolution components](<01_Schema_evolution_components.md>)
2. [Schema evolution support by connector](<02_Schema_evolution_support_by_connec.md>)
3. [Schema evolution support by format parser](<03_Schema_evolution_support_by_format.md>)
4. [Schema evolution support by engine](<04_Schema_evolution_support_by_engine.md>)
5. [Schema evolution by dataset](<05_Schema_evolution_by_dataset.md>)
6. [Example](<06_Example.md>)
