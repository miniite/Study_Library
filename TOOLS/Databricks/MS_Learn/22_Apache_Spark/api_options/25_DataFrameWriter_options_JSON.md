---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/25_DataFrameWriter_options_JSON"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - JSON

[← DataFrameWriter options - Excel](<24_DataFrameWriter_options_Excel.md>) · [DataFrameWriter options - ORC →](<26_DataFrameWriter_options_ORC.md>) · section 25/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing JSON files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `compression` | `none` | `none`, `bzip2`, `gzip`, `lz4`, `snappy`, `deflate`, `zstd` | Compression codec to use when writing. Applies to [json (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/json). |
| `dateFormat` | `yyyy-MM-dd` | A date format string | Format string for date column values. Applies to [json (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/json). |
| `encoding` | `UTF-8` | A `java.nio.charset.Charset` name | The character encoding for the output files. Applies to [json (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/json). |
| `ignoreNullFields` | value of `spark.sql.jsonGenerator.ignoreNullFields` | `true`, `false` | Whether to omit fields with null values from the JSON output. Applies to [json (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/json). |
| `lineSep` | `\n` | A string | The line separator string used between records. Applies to [json (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/json). |
| `locale` | `en-US` | A `java.util.Locale` identifier | A Java locale identifier that affects default date, timestamp, and decimal parsing within the JSON. |
| `pretty` | `false` | `true`, `false` | Whether to enable pretty (indented, multiline) JSON output. |
| `sortKeys` | `false` | `true`, `false` | Whether to sort the keys of JSON objects alphabetically in the output. Useful for producing deterministic output. |
| `timestampFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS][XXX]` | A timestamp format string | The format string for timestamp column values. Applies to [json (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/json). |
| `timestampNTZFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS]` | A timestamp format string | Format string for timestamp without timezone (`TimestampNTZType`) column values. |
| `writeNonAsciiCharacterAsCodePoint` | `false` | `true`, `false` | Whether to encode non-ASCII characters as `\uXXXX` Unicode escape sequences instead of literal UTF-8 characters in the output. |
