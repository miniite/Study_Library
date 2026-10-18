---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/11_DataFrameReader_options_Text"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - Text

[← DataFrameReader options - State store](<10_DataFrameReader_options_State_stor.md>) · [DataFrameReader options - XML →](<12_DataFrameReader_options_XML.md>) · section 11/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when reading text files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `encoding` | `UTF-8` | A `java.nio.charset.Charset` name | The name of the encoding of the TEXT file line separator. The content of the file is not affected by this option and is read as-is. |
| `lineSep` | None, which covers `\r`, `\r\n` and `\n` | A string | A string between two consecutive TEXT records. |
| `wholeText` | `false` | `true`, `false` | Whether to read a file as a single record. |
