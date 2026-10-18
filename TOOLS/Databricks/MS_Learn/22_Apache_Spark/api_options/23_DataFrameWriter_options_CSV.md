---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/23_DataFrameWriter_options_CSV"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - CSV

[← DataFrameWriter options - Delta Lake and Apache Iceberg](<22_DataFrameWriter_options_Delta_Lake.md>) · [DataFrameWriter options - Excel →](<24_DataFrameWriter_options_Excel.md>) · section 23/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing CSV files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `charToEscapeQuoteEscaping` | `\0` (not enabled) | A single character | The character used to escape the escape character when it differs from the quote character. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `compression` | `none` | `none (default)`, `bzip2`, `gzip`, `lz4`, `snappy`, `deflate`, `zstd` | Compression codec to use when writing. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `dateFormat` | `yyyy-MM-dd` | A date format string | Format string for date column values. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `emptyValue` | Empty string | Any string | The string written for empty (non-null) values. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `encoding` | `UTF-8` | A `java.nio.charset.Charset` name | The character encoding for the output files. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `escape` | `\` | A single character | The character used to escape quoted values. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `escapeQuotes` | `true` | `true`, `false` | Whether to escape quote characters inside quoted field values. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `header` | `false` | `true`, `false` | Whether to write column names as the first line of the output. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `ignoreLeadingWhiteSpace` | `false` | `true`, `false` | Whether to trim leading whitespace from values when writing. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `ignoreTrailingWhiteSpace` | `false` | `true`, `false` | Whether to trim trailing whitespace from values when writing. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `lineSep` | `\n` | A string | The line separator string used between records. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `locale` | `en-US` | A `java.util.Locale` identifier | A `java.util.Locale` identifier. A Java locale identified that affects default date, timestamp, and decimal parsing within the CSV. |
| `nullValue` | Empty string | Any string | String written for null values. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `quote` | `"` | A single character | The character used to quote field values that contain the separator. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `quoteAll` | `false` | `true`, `false` | Whether to enclose all field values in quotes regardless of content. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `sep` | `,` | A string | The field delimiter character. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `timestampFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS][XXX]` | A timestamp format string | The format string for timestamp column values. Applies to [csv (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/csv). |
| `timestampNTZFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS]` | A timestamp format string | Format string for timestamp without timezone (`TimestampNTZType`) column values. |
