---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/24_DataFrameWriter_options_Excel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - Excel

[← DataFrameWriter options - CSV](<23_DataFrameWriter_options_CSV.md>) · [DataFrameWriter options - JSON →](<25_DataFrameWriter_options_JSON.md>) · section 24/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing Excel files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `dataAddress` | None | A sheet name or cell reference string | The sheet name or starting cell for the write. If omitted, writes to a sheet named `Sheet1` starting at cell `A1`. Accepts a sheet name (`SheetName`) or a single cell reference (`SheetName!A1`). Cell ranges are not supported for writes. |
| `dateFormatInWrite` | `yyyy-mm-dd` | An Excel date format string | Excel cell format string applied to `Date` columns. Uses Excel format syntax. |
| `headerRows` | `0` | `0`, `1` | Whether to write column names as the first row. |
| `timestampNTZFormat` | `yyyy-mm-dd hh:mm:ss` | An Excel timestamp format string | Excel cell format string applied to `TimestampNTZ` and `Timestamp` columns. Uses Excel format syntax. |
| `version` | `xlsx` | `xlsx`, `xls` | The Excel file format version to write. |
