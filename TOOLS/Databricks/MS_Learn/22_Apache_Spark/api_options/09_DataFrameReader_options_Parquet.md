---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/09_DataFrameReader_options_Parquet"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - Parquet

[← DataFrameReader options - ORC](<08_DataFrameReader_options_ORC.md>) · [DataFrameReader options - State store →](<10_DataFrameReader_options_State_stor.md>) · section 9/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when reading Parquet files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `datetimeRebaseMode` | `LEGACY` | `EXCEPTION`, `LEGACY`, `CORRECTED` | Controls the rebasing of the DATE and TIMESTAMP values between Julian and Proleptic Gregorian calendars. |
| `int96RebaseMode` | `LEGACY` | `EXCEPTION`, `LEGACY`, `CORRECTED` | Controls the rebasing of the INT96 timestamp values between Julian and Proleptic Gregorian calendars. |
| `mergeSchema` | `false` | `true`, `false` | Whether to infer the schema across multiple files and to merge the schema of each file. |
| `readerCaseSensitive` | `true` | `true`, `false` | Specifies the case sensitivity behavior when `rescuedDataColumn` is enabled. If true, rescue the data columns whose names differ by case from the schema. When false, read the data in a case-insensitive manner. |
| `rescuedDataColumn` | None | A column name string | Whether to collect all data that can't be parsed due to: a data type mismatch, and schema mismatch (including column casing) to a separate column. This column is included by default when using Auto Loader. For more details refer to [What is the rescued data column?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#rescue). `COPY INTO` (legacy) does not support the rescued data column because you cannot manually set the schema using `COPY INTO`. Databricks recommends using Auto Loader for most ingestion scenarios. |
