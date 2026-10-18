---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/06_DataFrameReader_options_JSON"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - JSON

[← DataFrameReader options - Excel](<05_DataFrameReader_options_Excel.md>) · [DataFrameReader options - Kafka →](<07_DataFrameReader_options_Kafka.md>) · section 6/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when reading JSON files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `allowBackslashEscapingAnyCharacter` | `false` | `true`, `false` | Whether to allow backslashes to escape any character that succeeds it. If not enabled, only characters that are explicitly listed by the JSON specification can be escaped. |
| `allowComments` | `false` | `true`, `false` | Whether to allow the use of Java, C, and C++ style comments (`'/'`, `'*'`, and `'//'` varieties) within parsed content or not. |
| `allowNonNumericNumbers` | `true` | `true`, `false` | Whether to allow the set of not-a-number (`NaN`) tokens as legal floating number values. |
| `allowNumericLeadingZeros` | `false` | `true`, `false` | Whether to allow integral numbers to start with additional (ignorable) zeroes (for example, `000001`). |
| `allowSingleQuotes` | `true` | `true`, `false` | Whether to allow use of single quotes (apostrophe, character `'\'`) for quoting strings (names and String values). |
| `allowUnquotedControlChars` | `false` | `true`, `false` | Whether to allow JSON strings to contain unescaped control characters (ASCII characters with value less than 32, including tab and line feed characters) or not. |
| `allowUnquotedFieldNames` | `false` | `true`, `false` | Whether to allow use of unquoted field names, which are allowed by JavaScript, but not by the JSON specification. |
| `alternateVariantEncoding` | None | `Z85` | The encoding used for Variant values in the source JSON. Set to `Z85` to decode Variant values that have been Base85-encoded instead of stored as inline JSON. |
| `badRecordsPath` | None | A path string | The path to store files for recording the information about bad JSON records. Using the `badRecordsPath` option in a file-based data source has the following limitations:   - It is non-transactional and can lead to inconsistent results. - Transient errors are treated as failures. |
| `columnNameOfCorruptRecord` | `_corrupt_record` | A column name string | The column for storing records that are malformed and cannot be parsed. If the `mode` for parsing is set as `DROPMALFORMED`, this column will be empty. |
| `dateFormat` | `yyyy-MM-dd` | A date format string | The format for parsing date strings. |
| `dropFieldIfAllNull` | `false` | `true`, `false` | Whether to ignore columns of all null values or empty arrays and structs during schema inference. |
| `encoding` or `charset` | `UTF-8` | A `java.nio.charset.Charset` name | The name of the encoding of the JSON files. See `java.nio.charset.Charset` for list of options. You cannot use `UTF-16` and `UTF-32` when `multiline` is `true`. |
| `inferTimestamp` | `false` | `true`, `false` | Whether to try and infer timestamp strings as a `TimestampType`. When set to `true`, schema inference might take noticeably longer. You must enable `cloudFiles.inferColumnTypes` to use with Auto Loader. |
| `lineSep` | None, which covers `\r`, `\r\n`, and `\n` | A string | A string between two consecutive JSON records. |
| `locale` | `US` | A `java.util.Locale` identifier | A Java locale identifier that affects default date, timestamp, and decimal parsing within the JSON. |
| `maxNestingDepth` | `500` | Positive integers | The maximum allowed nesting depth for JSON objects and arrays. Increase this value for deeply nested documents. |
| `maxNumLen` | `1000` | Positive integers | The maximum length of number tokens in the JSON input. Increase this value for JSON with large numeric literals. |
| `maxStringLen` | unlimited | Positive integers | The maximum length of string values in the JSON input. Set to limit memory usage when parsing JSON with large strings. |
| `mode` | `PERMISSIVE` | `PERMISSIVE`, `DROPMALFORMED`, `FAILFAST` | Parser mode around handling malformed records. |
| `multiLine` | `false` | `true`, `false` | Whether the JSON records span multiple lines. |
| `prefersDecimal` | `false` | `true`, `false` | Attempts to infer strings as `DecimalType` instead of float or double type when possible. You must also use schema inference, either by enabling `inferSchema` or using `cloudFiles.inferColumnTypes` with Auto Loader. |
| `primitivesAsString` | `false` | `true`, `false` | Whether to infer primitive types like numbers and booleans as `StringType`. |
| `readerCaseSensitive` | `true` | `true`, `false` | Specifies the case sensitivity behavior when `rescuedDataColumn` is enabled. If true, rescue the data columns whose names differ by case from the schema. When false, read the data in a case-insensitive manner. Available in Databricks Runtime 13.3 and above. |
| `rescuedDataColumn` | None | A column name string | Whether to collect all data that can't be parsed due to a data type mismatch or schema mismatch (including column casing) to a separate column. This column is included by default when using Auto Loader. For more details, refer to [What is the rescued data column?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#rescue). `COPY INTO` (legacy) does not support the rescued data column because you cannot manually set the schema using `COPY INTO`. Databricks recommends using Auto Loader for most ingestion scenarios. |
| `singleVariantColumn` | None | A column name string | When set to a column name, ingests the entire JSON record as a single VARIANT column with the given name instead of parsing each field into its own column. The target table must contain a column of type VARIANT with that name. |
| `timestampFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS][XXX]` | A timestamp format string | The format for parsing timestamp strings. |
| `timestampNTZFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS]` | A timestamp format string | The format for parsing timestamp without timezone (`TimestampNTZType`) strings. |
| `timeZone` | None | A `java.time.ZoneId` string | The `java.time.ZoneId` to use when parsing timestamps and dates. |
| `upgradeExceptionAsBadRecord` | `false` | `true`, `false` | Whether to treat type upgrade exceptions (for example, when a value can't be widened to the declared column type) as bad records rather than throwing an exception. |
