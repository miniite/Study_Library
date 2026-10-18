---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening/03_Auto_Loader"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening - Auto Loader

[← Widen types with automatic schema evolution](<02_Widen_types_with_automatic_schema.md>) · [Disable the type widening table feature →](<04_Disable_the_type_widening_table_fe.md>) · section 3/8 of [Type widening](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Type widening support in Auto Loader is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Auto Loader supports type widening with automatic schema evolution. When you use Auto Loader to ingest data into a Delta Lake table with type widening and schema evolution enabled, column types are automatically widened to match the incoming data.

```python
(spark.readStream
  .format("cloudFiles")
  .option("cloudFiles.format", "json")
  .option("cloudFiles.schemaLocation", "<path-to-schema-location>")
  .load("<path-to-source-data>")
  .writeStream
  .option("mergeSchema", "true")
  .option("checkpointLocation", "<path-to-checkpoint>")
  .trigger(availableNow=True)
  .toTable("table_name")
)
```

See [Automatic type widening with Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/type-widening). Also, the target table must have type widening enabled. See [Enable type widening](#enable-type-widening).
