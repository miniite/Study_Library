---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/05_DataFrameReader_options_Excel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options - Excel

[← DataFrameReader options - CSV](<04_DataFrameReader_options_CSV.md>) · [DataFrameReader options - JSON →](<06_DataFrameReader_options_JSON.md>) · section 5/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when reading Excel files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `dataAddress` | None | A cell range or sheet name string | The cell range to read in Excel syntax. If omitted, reads all valid cells from the first sheet. Use `SheetName!C5:H10` to read a range from a named sheet, `C5:H10` to read a range from the first sheet, or `SheetName` to read all data from a specific sheet. |
| `headerRows` | `0` | `0`, `1` | Number of initial rows to use as column name headers. When `dataAddress` is specified, this applies within the cell range. When `0`, column names are auto-generated as `_c1`, `_c2`, `_c3`, etc. |
| `ignoreMissingSheet` | `false` | `true`, `false` | Whether to silently skip files that do not contain the sheet specified by `dataAddress`. When `false`, an error is thrown if a file is missing the requested sheet. Only applies when a sheet name is specified in `dataAddress`. |
| `includePhoneticRuns` | `false` | `true`, `false` | Whether to include phonetic annotations (such as pinyin or furigana) concatenated to cell string values when reading XLSX files. |
| `operation` | `readSheet` | `readSheet`, `listSheets` | The operation to perform on the Excel workbook. `readSheet` reads data from a sheet. `listSheets` returns a struct with fields `sheetIndex: long` and `sheetName: String` for each sheet. |
| `timestampNTZFormat` | `yyyy-MM-dd'T'HH:mm:ss[.SSS]` | A timestamp format string | Custom format string for timestamp-without-timezone values stored as strings in Excel. Custom date formats follow the formats at [Datetime patterns](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datetime-pattern). |
| `dateFormat` | `yyyy-MM-dd` | A date format string | Custom format string for string values read as `Date`. Custom date formats follow the formats at [Datetime patterns](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-datetime-pattern). |
