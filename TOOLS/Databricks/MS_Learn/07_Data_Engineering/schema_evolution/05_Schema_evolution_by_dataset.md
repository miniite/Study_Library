---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/schema_evolution/05_Schema_evolution_by_dataset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in Azure Databricks - Schema evolution by dataset

[← Schema evolution support by engine](<04_Schema_evolution_support_by_engine.md>) · [Example →](<06_Example.md>) · section 5/6 of [Schema evolution in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Understand how Azure Databricks handles schema evolution across connectors, parsers, engines, and datasets, for new, renamed, dropped, and retyped columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Streaming tables

Streaming tables support [merge schema evolution](<../../21_Tables/update_schema/02_Enable_schema_evolution.md#enable-schema-evolution>) behavior by default. Updating the schema does not require a manual restart but arbitrary schema changes require a full refresh.

In addition, you can add, drop, or rename columns and widen column types on a streaming table with `ALTER TABLE` as metadata-only changes, without a full refresh or a checkpoint reset (in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)). See [Update a streaming table schema with `ALTER TABLE`](<../streaming_table_schema_evolution/_index.md>).

- **New columns**: Supported. The query automatically restarts to resolve the schema mismatch.
- **Column renaming**: Supported. By default, when a source column is renamed, the query restarts to resolve the schema mismatch and the renamed column is treated as a new column added. With column mapping mode `name` enabled, you can instead rename a column in place using `ALTER TABLE ... RENAME COLUMN`, a metadata-only change that preserves the column's data without a full refresh or a checkpoint reset.
- **Dropped columns**: Supported. Dropped columns are treated as soft deletes, where new rows for the deleted column are set to NULL.
- **Type widening**: Supported. Type widening must be enabled either at the pipeline level or on the table directly. See [type widening in Lakeflow pipelines](<../../21_Tables/type_widening/06_Lakeflow_pipelines.md#lakeflow-pipelines>).
- **Other type changes**: Not supported. Updating the schema requires a full refresh.

### Materialized views

Any update to the schema or the defining query triggers a full recompute of the materialized view.

- **New columns**: Full recompute triggered.
- **Column renaming**: Full recompute triggered.
- **Dropped columns**: Full recompute triggered.
- **Type widening**: Full recompute triggered.
- **Other type changes**: Full recompute triggered.

### Delta tables

Delta tables support a variety of configurations to update table schema, including renaming, dropping, and widening the type of columns without rewriting table data. Configurations supported include [merge schema evolution](<../../21_Tables/update_schema/02_Enable_schema_evolution.md#enable-schema-evolution>), [column mapping](<../../21_Tables/column_mapping.md>), [type widening](<../../21_Tables/type_widening/01_Supported_type_changes.md#enable-type-widening>), and [overwriteSchema](<../../21_Tables/update_schema/_index.md>).

- **New columns**: Supported. Auto-evolves when merge schema evolution is enabled, without requiring a Delta table rewrite. If merge schema evolution is not enabled, updates fail.
- **Column renaming**: Supported. Can rename through manual `ALTER TABLE DDL` commands with column mapping enabled. Does not require a Delta table rewrite.
- **Dropped columns**: Supported. Can drop columns through manual `ALTER TABLE DDL` commands with column mapping enabled. Does not require a Delta table rewrite.
- **Type widening**: Supported. Automatically applies type change when type widening and merge schema evolution are enabled. You can widen columns through manual `ALTER TABLE DDL` commands when type widening is enabled. Without either configured, operations fail. See [Widen types with automatic schema evolution](<../../21_Tables/type_widening/02_Widen_types_with_automatic_schema.md#widen-types-with-automatic-schema-evolution>).
- **Other type changes**: Supported, but requires a full rewrite of the Delta Table. You must enable `overwriteSchema`, which enables a full rewrite of the Delta Table. Otherwise, operations fail.

### Views

If the view has a `column_list` that doesn't match the new schema, or it has a query that can't be parsed, the view becomes invalid. If it doesn't, you can enable schema evolution for type changes with `SCHEMA TYPE EVOLUTION` and for type changes, as well as new, renamed, and dropped columns with `SCHEMA EVOLUTION` (which is a superset of type evolution).

- **New columns**: Supported. With `SCHEMA EVOLUTION` mode, the view auto-evolves without any manual intervention if there's no explicit `column_list`. Otherwise, the view can become invalid and the user can't query it.
- **Columns renaming**: Supported. With `SCHEMA EVOLUTION` mode, the view auto-evolves without any manual intervention if there's no explicit `column_list`. Otherwise, the view can become invalid.
- **Dropped columns**: Supported. With `SCHEMA EVOLUTION` mode, the view auto-evolves without any manual intervention if there's no explicit `column_list`. Otherwise, the view can become invalid.
- **Type widening**: Supported. With `SCHEMA TYPE EVOLUTION` mode, the view auto-evolves for any type changes. With `SCHEMA EVOLUTION` mode, the view auto-evolves without any manual intervention if there's no explicit `column_list`. Otherwise, the view can become invalid.
- **Other type changes**: Supported. With `SCHEMA TYPE EVOLUTION` mode, the view auto-evolves for any type changes. With `SCHEMA EVOLUTION` mode, the view auto-evolves without any manual intervention if there's no explicit `column_list`. Otherwise, the view can become invalid.
