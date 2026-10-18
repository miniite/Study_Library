---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/04_DataFrameReader_options_CSV"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - CSV

[← DataFrameReader options - Avro](<03_DataFrameReader_options_Avro.md>) · [DataFrameReader options - Excel →](<05_DataFrameReader_options_Excel.md>) · section 4/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when reading CSV files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `badRecordsPath` | None | A path string | The path to store files for recording the information about bad CSV records. |
| `charToEscapeQuoteEscaping` | `\0` | A single character | The character used to escape the character used for escaping quotes. For example, for the following record: `[ " a\\", b ]`:   - If the character to escape the `'\'` is undefined, the record won't be parsed. The parser will read characters: `[a],[\],["],[,],[ ],[b]` and throw an error because it cannot find a closing quote. - If the character to escape the `'\'` is defined as `'\'`, the record will be read with 2 values: `[a\]` and `[b]`. |
| `columnNameOfCorruptRecord` | `_corrupt_record` | A column name string | Supported for Auto Loader. Not supported for `COPY INTO` (legacy). The column for storing records that are malformed and cannot be parsed. If the `mode` for parsing is set as `DROPMALFORMED`, this column will be empty. |
| `comment` | `\0` | A single character | Defines the character that represents a line comment when found in the beginning of a line of text. Use `'\0'` to disable comment skipping. |
| `dateFormat` | `yyyy-MM-dd` | A date format string | The format for parsing date strings. |
| `emptyValue` | Empty string | Any string | String representation of an empty value. |
| `enableDateTimeParsingFallback` | `false` | `true`, `false` | Whether to fall back to the legacy date and timestamp parsing behavior when a value cannot be parsed with the specified format. When `false`, parsing failures raise an error or produce null depending on `mode`. |
| `encoding` or `charset` | `UTF-8` | A `java.nio.charset.Charset` name | The name of the encoding of the CSV files. See `java.nio.charset.Charset` for the list of options. `UTF-16` and `UTF-32` cannot be used when `multiline` is `true`. |
| `enforceSchema` | `true` | `true`, `false` | Whether to forcibly apply the specified or inferred schema to the CSV files. If the option is enabled, headers of CSV files are ignored. This option is ignored by default when using Auto Loader to rescue data and allow schema evolution. |
| `escape` | `\` | A single character | The escape character to use when parsing the data. |
| `extension` | `csv` | A file extension string | The expected filename extension for reads. Files without this extension are filtered out. |
| `failOnUnknownFields` | `false` | `true`, `false` | Whether to fail when the CSV record contains columns not present in the schema. When `false`, unrecognized columns are silently dropped or rescued depending on `rescuedDataColumn`. |
| `failOnWidenedFields` | `false` | `true`, `false` | Whether to fail when a field value cannot be parsed as the declared schema type without widening. When `false`, type-widened values are silently rescued depending on `rescuedDataColumn`. Setting `failOnUnknownFields=true` can mask the effects of this option. |
| `header` | `false` | `true`, `false` | Whether the CSV files contain a header. Auto Loader assumes that files have headers when inferring the schema. |
| `ignoreLeadingWhiteSpace` | `false` | `true`, `false` | Whether to ignore leading whitespaces for each parsed value. |
| `ignoreTrailingWhiteSpace` | `false` | `true`, `false` | Whether to ignore trailing whitespaces for each parsed value. |
| `inferSchema` | `false` | `true`, `false` | Whether to infer the data types of the parsed CSV records or to assume all columns are of `StringType`. Requires an additional pass over the data if set to `true`. For Auto Loader, use `cloudFiles.inferColumnTypes` instead. |
| `inputBufferSize` | `1048576` (1 MB) | Positive integers | The buffer size in bytes for the CSV parser. Useful for tuning memory usage when parsing large CSV files. |
| `lineSep` | None, which covers `\r`, `\r\n`, and `\n` | A string | A string between two consecutive CSV records. |
| `locale` | `US` | A `java.util.Locale` identifier | A Java locale identified that affects default date, timestamp, and decimal parsing within the CSV. |
| `maxCharsPerColumn` | `-1` | Positive integers, or `-1` for unlimited | Maximum number of characters expected from a value to parse. Can be used to avoid memory errors. Defaults to `-1`, which means unlimited. |
| `maxColumns` | `20480` | Positive integers | The hard limit of how many columns a record can have. |
| `mergeSchema` | `false` | `true`, `false` | Whether to infer the schema across multiple files and to merge the schema of each file. Enabled by default for Auto Loader when inferring the schema. |
| `mode` | `PERMISSIVE` | `PERMISSIVE`, `DROPMALFORMED`, `FAILFAST` | Parser mode around handling malformed records. |
| `multiLine` | `false` | `true`, `false` | Whether the CSV records span multiple lines. |
| `nanValue` | `NaN` | Any string | The string representation of a non-a-number value when parsing `FloatType` and `DoubleType` columns. |
| `negativeInf` | `-Inf` | Any string | The string representation of negative infinity when parsing `FloatType` or `DoubleType` columns. |
| `nullValue` | Empty string | Any string | String representation of a null value. |
| `parserCaseSensitive` (deprecated) | `false` | `true`, `false` | While reading files, whether to align columns declared in the header with the schema case sensitively. This is `true` by default for Auto Loader. Columns that differ by case will be rescued in the `rescuedDataColumn` if enabled. This option has been deprecated in favor of `readerCaseSensitive`. |
| `positiveInf` | `Inf` | Any string | The string representation of positive infinity when parsing `FloatType` or `DoubleType` columns. |
| `preferDate` | `true` | `true`, `false` | Attempts to infer strings as dates instead of timestamp when possible. You must also use schema inference, either by enabling `inferSchema` or using `cloudFiles.inferColumnTypes` with Auto Loader. |
| `quote` | `"` | A single character | The character used for escaping values where the field delimiter is part of the value. |
| `readerCaseSensitive` | `true` | `true`, `false` | Specifies the case sensitivity behavior when `rescuedDataColumn` is enabled. If true, rescue the data columns whose names differ by case from the schema. When false, read the data in a case-insensitive manner. |
| `rescuedDataColumn` | None | A column name string | Whether to collect all data that can't be parsed due to: a data type mismatch, and schema mismatch (including column casing) to a separate column. This column is included by default when using Auto Loader. For more details refer to [What is the rescued data column?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#rescue). `COPY INTO` (legacy) does not support the rescued data column because you cannot manually set the schema using `COPY INTO`. Databricks recommends using Auto Loader for most ingestion scenarios. |
| `sep` or `delimiter` | `,` | A string | The separator string between columns. |
| `singleVariantColumn` | None | A column name string | When set to a column name, reads the entire CSV record into a single `VariantType` column with that name instead of parsing each field into its own column. Requires `header=true`. |
| `skipRows` | `0` | Positive integers or `0` | The number of rows from the beginning of the CSV file that should be ignored, including commented and empty rows. If `header` is true, the header will be the first unskipped and uncommented row. |
| `timeFormat` | `HH:mm:ss` | A time format string | The format for parsing `TimeType` column values. |
| `timestampFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS][XXX]` | A timestamp format string | The format for parsing timestamp strings. |
| `timestampNTZFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS]` | A timestamp format string | The format for parsing timestamp without timezone (`TimestampNTZType`) strings. |
| `timeZone` | None | A `java.time.ZoneId` string | The `java.time.ZoneId` to use when parsing timestamps and dates. |
| `unescapedQuoteHandling` | `STOP_AT_DELIMITER` | `STOP_AT_CLOSING_QUOTE`, `BACK_TO_DELIMITER`, `STOP_AT_DELIMITER`, `SKIP_VALUE`, `RAISE_ERROR` | The strategy for handling unescaped quotes. The behavior of each allowed option is as follows:   - `STOP_AT_CLOSING_QUOTE`: If unescaped quotes are found in the input, accumulate the quote character and proceed parsing the value as a quoted value, until a closing quote is found. - `BACK_TO_DELIMITER`: If unescaped quotes are found in the input, consider the value as an unquoted value. This will make the parser accumulate all characters of the current parsed value until the delimiter defined by `sep` is found. If no delimiter is found in the value, the parser will continue accumulating characters from the input until a delimiter or line ending is found. - `STOP_AT_DELIMITER`: If unescaped quotes are found in the input, consider the value as an unquoted value. This will make the parser accumulate all characters until the delimiter defined by `sep`, or a line ending is found in the input. - `SKIP_VALUE`: If unescaped quotes are found in the input, the content parsed for the given value will be skipped (until the next delimiter is found) and the value set in `nullValue` will be produced instead. - `RAISE_ERROR`: If unescaped quotes are found in the input, a `TextParsingException` will be thrown. |
