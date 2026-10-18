---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/excel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/excel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and stream Excel files

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/formats/excel)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks reads and streams Excel files (.xls, .xlsx) without external libraries, supporting multi-sheet workbooks, schema inference, cell ranges, and batch or streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/excel](https://learn.microsoft.com/en-us/azure/databricks/query/formats/excel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks includes built-in support for reading `.xls` and `.xlsx` files, eliminating the need for external libraries or manual file conversions. You can read any sheet from a multi-sheet workbook, target specific cell ranges, automatically infer schema and data types, and work with formula values as their computed results. Excel files can be read from cloud storage or uploaded directly in the **Add Data** UI, and support both batch and streaming workloads using Auto Loader.

## Prerequisites

Reading and streaming Excel files requires Databricks Runtime 17.1 or above and [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) for streaming workloads.

## Options

Use the `.option()` and `.options()` methods of `DataFrameReader` to configure Excel data sources. For a complete list of supported options, see [`DataFrameReader` Excel options](<../22_Apache_Spark/api_options/_index.md>) and [`DataFrameWriter` Excel options](<../22_Apache_Spark/api_options/_index.md>).

## Usage

The following examples demonstrate reading Excel files using the Spark batch (`spark.read`) and streaming APIs. By default, the parser reads all cells from the top-left to the bottom-right non-empty cell in the first sheet; use the `dataAddress` option to target a specific sheet or cell range. Schema is inferred automatically, or you can specify your own.

### Create or modify a table in the UI

You can use the **Create or modify table** UI to create tables from Excel files. Start by [uploading an Excel file](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table) or [selecting an Excel file from a volume or an external location](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/add-data-external-locations). Choose the sheet, adjust the number of header rows, and optionally specify a cell range. The UI supports creating a single table from the selected file and sheet.

### Read Excel files

You can read an Excel file from cloud storage (for example, S3, ADLS) using `spark.read.excel` or SQL's `read_files` function.

#### Python

```python
# Read the first sheet from a single Excel file or from multiple Excel files in a directory
df = (spark.read.excel(<path to excel directory or file>))

# Infer schema field name from the header row
df = (spark.read
       .option("headerRows", 1)
       .excel(<path to excel directory or file>))

# Read a specific sheet and range
df = (spark.read
       .option("headerRows", 1)
       .option("dataAddress", "Sheet1!A1:E10")
       .excel(<path to excel directory or file>))
```

#### SQL

```sql
-- Read an entire Excel file
CREATE TABLE my_table AS
SELECT * FROM read_files(
  "<path to excel directory or file>",
  schemaEvolutionMode => "none"
);

-- Read a specific sheet and range
CREATE TABLE my_sheet_table AS
SELECT * FROM read_files(
  "<path to excel directory or file>",
  format => "excel",
  headerRows => 1,
  dataAddress => "Sheet1!A2:D10",
  schemaEvolutionMode => "none"
);
```

### Stream Excel files using Auto Loader

You can stream Excel files using Auto Loader by setting `cloudFiles.format` to `excel`. For example:

```python
df = (
  spark
    .readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "excel")
    .option("cloudFiles.inferColumnTypes", True)
    .option("headerRows", 1)
    .option("cloudFiles.schemaLocation", "<path to schema location dir>")
    .option("cloudFiles.schemaEvolutionMode", "none")
    .load(<path to excel directory or file>)
)
(df.writeStream
  .format("delta")
  .option("mergeSchema", "true")
  .option("checkpointLocation", "<path to checkpoint location dir>")
  .table(<table name>))
```

### Ingest Excel files using `COPY INTO`

Use `COPY INTO` to load Excel files from cloud storage into a Delta table idempotently.

```sql
CREATE TABLE IF NOT EXISTS excel_demo_table;

COPY INTO excel_demo_table
FROM "<path to excel directory or file>"
FILEFORMAT = EXCEL
FORMAT_OPTIONS ('mergeSchema' = 'true')
COPY_OPTIONS ('mergeSchema' = 'true');
```

### List sheets

You can list the sheets in an Excel file using the `listSheets` operation. The returned schema is a `struct` with the following fields:

- `sheetIndex`: long
- `sheetName`: String

For example:

#### Python

```python
# List the name of the Sheets in an Excel file
df = (spark.read.format("excel")
       .option("operation", "listSheets")
       .load(<path to excel directory or file>))
```

#### SQL

```sql
SELECT * FROM read_files("<path to excel directory or file>",
  schemaEvolutionMode => "none",
  operation => "listSheets"
)
```

### Parse complex non-structured Excel sheets

For complex, non-structured Excel sheets (for example, multiple tables per sheet, data islands), Databricks recommends extracting the cell ranges you need to create your Spark DataFrames using the `dataAddress` options.

```python
df = (spark.read.format("excel")
       .option("headerRows", 1)
       .option("dataAddress", "Sheet1!A1:E10")
       .load(<path to excel directory or file>))
```

## Limitations

- Password-protected files are not supported.
- Only one header row is supported.
- Merged cell values only populate the top-left cell. Remaining child cells are set to `NULL`.
- Streaming Excel files using Auto Loader is supported, but schema evolution is not. You must explicitly set `schemaEvolutionMode="None"`.
- "Strict Open XML Spreadsheet (Strict OOXML)" is not supported.
- Macro execution in `.xlsm` files is not supported.
- The `ignoreCorruptFiles` option is not supported.

## FAQ

Find answers to frequently asked questions about the Excel connector in Lakeflow Connect.

**Can I read all sheets at once?**

The parser reads only one sheet from an Excel file at a time. By default, it reads the first sheet. You can specify a different sheet using the `dataAddress` option. To process multiple sheets, first retrieve the list of sheets by setting the `operation` option to `listSheets`, then iterate over the sheet names and read each one by providing its name in the `dataAddress` option.

**Can I ingest Excel files with complex layouts or multiple tables per sheet?**

By default, the parser reads all Excel cells from the top-left cell to the bottom-right non-empty cell. You can specify a different cell range using the `dataAddress` option.

**How are formulas and merged cells handled?**

Formulas are ingested as their computed values. For merged cells, only the top-left value is retained (child cells are `NULL`).

**Can I use Excel ingestion in Auto Loader and streaming jobs?**

Yes, you can stream Excel files using `cloudFiles.format = "excel"`. However, schema evolution is not supported, so you must set `"schemaEvolutionMode"` to `"None"`.

**Is password-protected Excel supported?**

No. If this functionality is critical to your workflows, contact your Databricks account representative.

## Additional resources

- [Read and write CSV files](<csv/_index.md>): If your data source can export to CSV, CSV is a simpler format with broader tooling support and no dependency on a dedicated parser.
