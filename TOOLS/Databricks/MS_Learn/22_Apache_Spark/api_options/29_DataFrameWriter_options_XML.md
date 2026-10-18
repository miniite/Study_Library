---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/29_DataFrameWriter_options_XML"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - XML

[← DataFrameWriter options - Text](<28_DataFrameWriter_options_Text.md>) · [DataStreamWriter options →](<30_DataStreamWriter_options.md>) · section 29/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 29/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing XML files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `arrayElementName` | `item` | Any string | The element name for array elements that have no explicit name. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `attributePrefix` | `_` | Any string | The prefix prepended to field names that correspond to XML attributes. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `compression` | `none` | `none`, `bzip2`, `gzip`, `lz4`, `snappy`, `deflate`, `zstd` | Compression codec to use when writing. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `dateFormat` | `yyyy-MM-dd` | A date format string | Format string for date column values. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `declaration` | `version="1.0" encoding="UTF-8" standalone="yes"` | An XML declaration string, or empty string to suppress | The XML declaration string written at the top of each output file. Set to an empty string to suppress the declaration. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `encoding` | `UTF-8` | A `java.nio.charset.Charset` name | The character encoding for the output files. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `indent` | 4 spaces | Any string | The string used to indent child elements in the output. Set to an empty string to turn off indentation and write each row on a single line. |
| `locale` | `en-US` | A `java.util.Locale` identifier | A Java locale identifier that affects default date, timestamp, and decimal formatting within the XML. |
| `nullValue` | `null` | Any string | The string written for null values. When set to `null`, attributes and child elements for null fields are omitted. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `rootTag` | `ROWS` | Any string | The root element tag that wraps all row elements in the output. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `rowTag` | `ROW` | Any string | The element tag that represents a row in the output. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `singleVariantColumn` | None | A column name string | The name of the single Variant column to write to XML files. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `timestampFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS][XXX]` | A timestamp format string | The format string for timestamp column values. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `timestampNTZFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS]` | A timestamp format string | Format string for timestamp without timezone column values. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `validateName` | `true` | `true`, `false` | Whether to throw an exception if a column name is not a valid XML element identifier. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
| `valueTag` | `_VALUE` | Any string | The field name used for character data in XML elements that also have attributes or child elements. Applies to [xml (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/xml). |
