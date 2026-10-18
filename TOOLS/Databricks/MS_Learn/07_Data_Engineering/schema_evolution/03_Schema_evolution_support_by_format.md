---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/schema_evolution/03_Schema_evolution_support_by_format"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schema evolution in Azure Databricks - Schema evolution support by format parser

[← Schema evolution support by connector](<02_Schema_evolution_support_by_connec.md>) · [Schema evolution support by engine →](<04_Schema_evolution_support_by_engine.md>) · section 3/6 of [Schema evolution in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Understand how Azure Databricks handles schema evolution across connectors, parsers, engines, and datasets, for new, renamed, dropped, and retyped columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### `from_json` parser

The [`from_json`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_json) parser does not support schema evolution. You must update the schema manually. When using `from_json` within Lakeflow pipelines, automatic schema evolution can be enabled with [`schemaLocationKey`](<../from_json_schema_evolution/_index.md>) and [`schemaEvolutionMode`](<../from_json_schema_evolution/05_Evolve_the_schema_using_schemaEvol.md#evolve-the-schema-using-schemaevolutionmode>).

- **New columns**: When automatic schema evolution is enabled, it behaves like Auto Loader.
- **Columns renaming**: When automatic schema evolution is enabled, it behaves like Auto Loader.
- **Dropped columns**: When automatic schema evolution is enabled, it behaves like Auto Loader.
- **Type widening**: When automatic schema evolution is enabled, it behaves like Auto Loader.
- **Other type changes**: When automatic schema evolution is enabled, it behaves like Auto Loader.

### `from_avro` and `from_protobuf` parsers

The [`from_avro`](<../../06_Data_guides/avro_dataframe/_index.md>) and [`from_protobuf`](<../../06_Data_guides/protocol_buffers/_index.md>) parsers behave the same way. The schema can be fetched from the [Confluent Schema Registry](<../../06_Data_guides/avro_dataframe/02_Example_with_Schema_Registry.md#example-with-schema-registry>), or the user can provide a schema and must update the schema manually. There is no concept of schema evolution within the `from_avro` or `from_protobuf` function; it must be handled by the execution engine and Schema Registry.

- **New columns**: Supported with Confluent Schema Registry. Otherwise, user must update schema manually.
- **Column renaming**: Supported with Confluent Schema Registry. Otherwise, user must update schema manually.
- **Dropped columns**: Supported with Confluent Schema Registry. Otherwise, user must update schema manually.
- **Type widening**: Supported with Confluent Schema Registry. Otherwise, user must update schema manually.
- **Other type changes**: Supported with Confluent Schema Registry. Otherwise, user must update schema manually.

### `from_csv` and `from_xml` parsers

The [`from_csv`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_csv) and [`from_xml`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_xml) parsers do not support schema evolution.

- **New columns**: Not supported
- **Column renaming**: Not supported
- **Dropped columns**: Not supported
- **Type widening**: Not supported
- **Other type changes**: Not supported
