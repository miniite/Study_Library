---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/schema_evolution/02_Schema_evolution_support_by_connec"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in Azure Databricks - Schema evolution support by connector

[← Schema evolution components](<01_Schema_evolution_components.md>) · [Schema evolution support by format parser →](<03_Schema_evolution_support_by_format.md>) · section 2/6 of [Schema evolution in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Understand how Azure Databricks handles schema evolution across connectors, parsers, engines, and datasets, for new, renamed, dropped, and retyped columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections detail how each Azure Databricks component handles different types of schema changes.

### Auto Loader

Auto Loader supports column changes and type widening. Configure automatic schema evolution with `cloudFiles.schemaEvolutionMode` and `rescuedDataColumn`. You can manually set `schemaHints` or an immutable `schema`. When evolving the schema automatically, the stream initially fails. On restart, the evolved schema is used. See [How does Auto Loader schema evolution work?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#how-does-auto-loader-schema-evolution-work).

- **New columns**: Supported, depending on the `schemaEvolutionMode` selected. Fail with a manual restart required to add new columns to the schema.
- **Column renaming**: Supported, depending on the `schemaEvolutionMode` selected. The renamed column is treated as a new column added, and the old column is populated with `NULL` for new rows. Fail with a manual restart required to update the schema.
- **Dropped columns**: Supported. Treated as soft deletes, where new rows for the deleted column are set to `NULL`.
- **Type widening**: Supported in Databricks Runtime 16.4 and above with `schemaEvolutionMode` set to `addNewColumnsWithTypeWidening`. Supported data type changes are widened automatically. Unsupported type changes are captured in the `rescuedDataColumn`. See [Automatic type widening with Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/type-widening).
- **Other type changes**: Not supported. Type changes are captured in the `rescuedDataColumn` if `rescueDataColumn` has been set and `schemaEvolutionMode` set to `rescue`. Otherwise, requires a manual schema change.

### Delta connector

The Delta connector can support schema evolution. If reading from a Delta table with [column mapping](<../../21_Tables/column_mapping.md#schema-tracking>) and [schemaTrackingLocation](https://docs.delta.io/latest/delta-streaming.html#id21:%7E:text=withEventTimeOrder.enabled%20true-,Tracking%20non%2Dadditive%20schema%20changes,Note) enabled, it supports schema evolution for column renaming and dropped columns. You must set the correct Spark config for each of those respective changes to evolve the schema without stopping the stream. Otherwise, the stream evolves its tracked schema whenever a change is detected and then stops. You must then manually restart the streaming query to resume processing.

- **New columns**: Supported. With `mergeSchema` enabled, new columns are added automatically. Otherwise, the query fails and you must restart the stream to add the new columns to the schema, but the Delta table does not require a rewrite.
- **Column renaming**: Supported. You can evolve schema within a streaming query with the Spark configuration `spark.databricks.delta.streaming.allowSourceColumnRename`.
- **Dropped columns**: Supported. You can evolve schema within a streaming query with the Spark configuration `spark.databricks.delta.streaming.allowSourceColumnDrop`.
- **Type widening**: Supported in Databricks Runtime 16.4 LTS and above. With `mergeSchema` enabled and type widening enabled on the target table, type changes are handled automatically. You can enable type widening with the `delta.enableTypeWidening` table property. See [Type widening](<../../21_Tables/type_widening/_index.md>).
- **Other type changes**: Not supported.

### SaaS and CDC connectors

The SaaS and CDC connectors evolve the schema automatically when columns change. This is handled through an automatic restart when a change is detected. Type changes require a full refresh.

- **New columns**: Supported. The query automatically restarts to resolve schema mismatch.
- **Column renaming**: Supported. The query automatically restarts to resolve schema mismatch. The renamed column is treated as a new column added.
- **Dropped columns**: Supported. Dropped columns are treated as soft deletes, where new rows for the deleted column are set to `NULL`.
- **Type widening**: Not supported. Updating the schema requires a full refresh.
- **Other type changes**: Not supported. Updating the schema requires a full refresh.

### Kinesis, Kafka, Pub/Sub, and Pulsar connectors

No native schema evolution supported. Each of the connector functions returns a binary blob. Schema evolution is handled by the format parser.

- **New columns**: Handled by the format parser.
- **Column renaming**: Handled by the format parser.
- **Dropped columns**: Handled by the format parser.
- **Type widening**: Handled by the format parser.
- **Other type changes**: Handled by the format parser.
