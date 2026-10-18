---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/12_DataFrameReader_options_XML"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - XML

[← DataFrameReader options - Text](<11_DataFrameReader_options_Text.md>) · [DataStreamReader options →](<13_DataStreamReader_options.md>) · section 12/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when reading XML files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `rowTag` | None | Any string | The row tag of the XML files to treat as a row. In the example XML `<book> <page><page>...<book>`, the appropriate value is `page`. This is a required option. |
| `samplingRatio` | `1.0` | `0.0` to `1.0` | Defines a fraction of rows used for schema inference. XML built-in functions ignore this option. |
| `excludeAttribute` | `false` | `true`, `false` | Whether to exclude attributes in elements. |
| `mode` | None | `PERMISSIVE`, `DROPMALFORMED`, `FAILFAST` | Mode for dealing with corrupt records during parsing.   - `PERMISSIVE`: For corrupted records, puts the malformed string into a field configured by `columnNameOfCorruptRecord`, and sets malformed fields to `null`. To keep corrupt records, you can set a `string` type field named `columnNameOfCorruptRecord` in a user-defined schema. If a schema does not have the field, corrupt records are dropped during parsing. When inferring a schema, the parser implicitly adds a `columnNameOfCorruptRecord` field in an output schema. - `DROPMALFORMED`: Ignores corrupted records. This mode is unsupported for XML built-in functions. - `FAILFAST`: Throws an exception when the parser meets corrupted records. |
| `inferSchema` | `true` | `true`, `false` | If `true`, attempts to infer an appropriate type for each resulting DataFrame column. If `false`, all resulting columns are of `string` type. XML built-in functions ignore this option. |
| `columnNameOfCorruptRecord` | `spark.sql.columnNameOfCorruptRecord` | A column name string | Allows renaming the new field that contains a malformed string created by `PERMISSIVE` mode. |
| `attributePrefix` | None | Any string | The prefix for attributes to differentiate attributes from elements. This will be the prefix for field names. Default is `_`. Can be empty for reading XML, but not for writing. Also applies to [DataFrameWriter XML options](#batch-writer-xml). |
| `valueTag` | `_VALUE` | Any string | The tag used for the character data within elements that also have attribute(s) or child element(s) elements. User can specify the `valueTag` field in the schema or it will be added automatically during schema inference when character data is present in elements with other elements or attributes. Also applies to [DataFrameWriter XML options](#batch-writer-xml). |
| `encoding` | `UTF-8` | A `java.nio.charset.Charset` name | For reading, decodes the XML files by the given encoding type. For writing, specifies encoding (charset) of saved XML files. XML built-in functions ignore this option. Also applies to [DataFrameWriter XML options](#batch-writer-xml). |
| `ignoreSurroundingSpaces` | `true` | `true`, `false` | Whether white spaces surrounding values must be skipped. Whitespace-only character data are ignored. |
| `rowValidationXSDPath` | None | A file path string | Path to an optional XSD file that is used to validate the XML for each row individually. Rows that fail to validate are treated like parse errors. The XSD does not otherwise affect the schema, whether specified or inferred. |
| `ignoreNamespace` | `false` | `true`, `false` | If `true`, namespaces' prefixes on XML elements and attributes are ignored. Tags `<abc:author>` and `<def:author>`, for example, are treated as if both are just `<author>`. Namespaces cannot be ignored on the `rowTag` element, only its read children. XML parsing is not namespace-aware even if `false`. |
| `timestampFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS][XXX]` | A timestamp format string | Custom timestamp format string that follows the [datetime pattern](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datetime-pattern) format. This applies to `timestamp` type. Also applies to [DataFrameWriter XML options](#batch-writer-xml). |
| `timestampNTZFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS]` | A timestamp format string | Custom format string for timestamp without timezone that follows the datetime pattern format. This applies to TimestampNTZType type. Also applies to [DataFrameWriter XML options](#batch-writer-xml). |
| `dateFormat` | `yyyy-MM-dd` | A date format string | Custom date format string that follows the [datetime pattern](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datetime-pattern) format. This applies to date type. Also applies to [DataFrameWriter XML options](#batch-writer-xml). |
| `locale` | `en-US` | An IETF BCP 47 language tag | Sets a locale as a language tag in IETF BCP 47 format. For instance, `locale` is used while parsing dates and timestamps. |
| `nullValue` | string `null` | Any string | Sets the string representation of a null value. When this is `null`, the parser does not write attributes and elements for fields. Also applies to [DataFrameWriter XML options](#batch-writer-xml). |
| `readerCaseSensitive` | `true` | `true`, `false` | Specifies the case sensitivity behavior when rescuedDataColumn is enabled. If true, rescue the data columns whose names differ by case from the schema. When false, read the data in a case-insensitive manner. |
| `rescuedDataColumn` | None | A column name string | Whether to collect all data that can't be parsed due to a data type mismatch and schema mismatch (including column casing) to a separate column. This column is included by default when using Auto Loader. For more details, see [What is the rescued data column?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#rescue). `COPY INTO` (legacy) does not support the rescued data column because you cannot manually set the schema using `COPY INTO`. Databricks recommends using Auto Loader for most ingestion scenarios. |
| `singleVariantColumn` | `none` | A column name string | Specifies the name of the single variant column. If this option is specified for reading, parse the entire XML record into a single Variant column with the given option string value as the column's name. If this option is specified for writing, write the value of the single Variant column to XML files. Also applies to [DataFrameWriter XML options](#batch-writer-xml). |
| `useLegacyXMLParser` | `true` | `true`, `false` | Whether to use the legacy XML parser. The legacy parser has less stringent validation for malformed content but is less memory-efficient. Set to `false` to opt into the stricter default parser. |
| `wildcardColName` | `xs_any` | A column name string | The column name used to capture XML elements that match the wildcard (`xs:any`) schema element. Cannot be used together with `rescuedDataColumn`. |
