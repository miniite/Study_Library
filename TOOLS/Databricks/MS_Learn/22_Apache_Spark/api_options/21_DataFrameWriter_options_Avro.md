---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/21_DataFrameWriter_options_Avro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - Avro

[← DataFrameWriter options](<20_DataFrameWriter_options.md>) · [DataFrameWriter options - Delta Lake and Apache Iceberg →](<22_DataFrameWriter_options_Delta_Lake.md>) · section 21/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing Avro files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `avroSchema` | None | A JSON schema string | The full Avro schema as a JSON string. Use this option to convert Spark SQL types to specific Avro types. Applies to [Read and write Avro files](<../../06_Data_guides/avro.md>). |
| `avroSchemaUrl` | None | A URL string | A URL pointing to an Avro schema file. Use instead of `avroSchema` when the schema is stored externally. Mutually exclusive with `avroSchema`. Applies to [Read and write Avro files](<../../06_Data_guides/avro.md>). |
| `compression` | `snappy` | `uncompressed`, `deflate`, `snappy (default)`, `bzip2`, `xz`, `zstandard` | Compression codec to use when writing. Applies to [Read and write Avro files](<../../06_Data_guides/avro.md>). |
| `recordName` | `topLevelRecord` | Any string | The top-level record name in the output Avro schema. Applies to [Read and write Avro files](<../../06_Data_guides/avro.md>). |
| `positionalFieldMatching` | `false` | `true`, `false` | Whether to match columns between the Spark schema and the Avro schema by field position instead of by name. Applies to [Read and write Avro files](<../../06_Data_guides/avro.md>). |
| `recordNamespace` | Empty string | Any string | The namespace for the top-level record in the output Avro schema. Applies to [Read and write Avro files](<../../06_Data_guides/avro.md>). |
