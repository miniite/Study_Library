---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/03_DataFrameReader_options_Avro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - Avro

[← DataFrameReader options - Common](<02_DataFrameReader_options_Common.md>) · [DataFrameReader options - CSV →](<04_DataFrameReader_options_CSV.md>) · section 3/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when reading Avro files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `avroSchema` | None | An Avro schema string | Optional schema specified by a user in Avro format. When reading Avro, this option can be set to an evolved schema that is compatible but different from the actual Avro schema. The deserialization schema is consistent with the evolved schema. For example, if you set an evolved schema containing one additional column with a default value, the read result contains the new column too. |
| `avroSchemaEvolutionMode` | `none` | `none`, `restart` | How to handle schema evolution when using a schema registry. `none` ignores schema changes and continues the job. `restart` raises an `UnknownFieldException` when schema changes are detected and requires a job restart. |
| `datetimeRebaseMode` | `LEGACY` | `EXCEPTION`, `LEGACY`, `CORRECTED` | Controls the rebasing of the DATE and TIMESTAMP values between Julian and Proleptic Gregorian calendars. |
| `enableStableIdentifiersForUnionType` | `false` | `true`, `false` | Whether to use stable field names for Avro Union types. When enabled, union type field names are derived from their type names in lowercase (for example, `member_int`, `member_string`). Throws an exception if two type names are identical after lowercasing. |
| `mergeSchema` | `false` | `true`, `false` | Whether to infer the schema across multiple files and to merge the schema of each file. `mergeSchema` for Avro does not relax data types. |
| `mode` | `FAILFAST` | `FAILFAST`, `PERMISSIVE`, `DROPMALFORMED` | Parser mode for handling corrupt records. `FAILFAST` throws an exception. `PERMISSIVE` sets malformed fields to null. `DROPMALFORMED` silently drops bad records. |
| `readerCaseSensitive` | `true` | `true`, `false` | Specifies the case sensitivity behavior when `rescuedDataColumn` is enabled. If true, rescue the data columns whose names differ by case from the schema. When false, read the data in a case-insensitive manner. |
| `recursiveFieldMaxDepth` | None | `0` to `15` | The maximum recursion depth for recursive Avro fields. Set to `1` to truncate all recursive fields, `2` to allow one level of recursion, and so on up to `15`. When unset or `0`, recursive fields are not permitted. |
| `rescuedDataColumn` | None | A column name string | Whether to collect all data that can't be parsed due to: a data type mismatch, and schema mismatch (including column casing) to a separate column. This column is included by default when using Auto Loader. `COPY INTO` (legacy) does not support the rescued data column because you cannot manually set the schema using `COPY INTO`. Databricks recommends using Auto Loader for most ingestion scenarios. For more details refer to [What is the rescued data column?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#rescue). |
| `stableIdentifierPrefixForUnionType` | `member_` | Any string | The prefix to use for stable union type field names when `enableStableIdentifiersForUnionType=true`. |
