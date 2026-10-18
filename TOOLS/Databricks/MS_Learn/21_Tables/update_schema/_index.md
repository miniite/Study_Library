---
id: "TOOLS/Databricks/MS_Learn/21_Tables/update_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update table schemas with schema evolution

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Databricks supports explicit DDL and automatic schema evolution to add, rename, reorder, drop, or change columns in Delta Lake and Apache Iceberg tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema](https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tables support schema evolution, allowing modifications to table structure as data requirements change. The following types of changes are supported:

- Adding new columns at arbitrary positions
- Reordering existing columns
- Renaming existing columns
- Type widening existing columns, see [Widen types with automatic schema evolution](<../type_widening/02_Widen_types_with_automatic_schema.md#widen-types-with-automatic-schema-evolution>)

Make these changes explicitly using DDL or implicitly using DML.

Important

Schema updates conflict with all concurrent write operations. Databricks recommends coordinating schema changes to avoid write conflicts.

Updating a table schema terminates any streams reading from that table. To continue processing, restart the stream using the methods described in [Production considerations for Structured Streaming](<../../07_Data_Engineering/production_5d6866/_index.md>).

## Sections (read in order)

1. [Manual schema changes](<01_Manual_schema_changes.md>)
2. [Enable schema evolution](<02_Enable_schema_evolution.md>)
3. [Replace table schema](<03_Replace_table_schema.md>)
