---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/01_Source_and_output"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Source and output

[← overview](<_index.md>) · [AI Function →](<02_AI_Function.md>) · section 1/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Source

Imports data into Designer from a Unity Catalog table or other supported source. To select a source, search for a table or file by name, or browse by catalog and schema. You can also create a new table from this pane.

After you select a table, the pane shows the table's name, owner, and last updated time. Click **Select a new data source** to change the source. Changing the source invalidates the output cache for all downstream operators.

You can also use a Unity Catalog metric view as a source. When you select a metric view, select the dimensions and measures to include, and Designer generates the aggregated query for you.

For the full range of data ingestion options, including targeting an entire Unity Catalog volume or folder, see [Ingest data into Lakeflow Designer](<../ingest_data.md>).

### Enter Data

Creates a table by typing values into a spreadsheet-style editor. Use this operator to add small amounts of reference data, such as lookup values or test data, without creating a separate source table.

| Field | Description |
| --- | --- |
| Table Data | Enter your data as a table. The first row defines the column headers, and the remaining rows are the data. Designer infers each column's data type from its values. |

### Output

Exports data out of Designer. The Output operator can write results to a Unity Catalog table, publish them as a materialized view, or write them to a file in a Unity Catalog volume. Select the destination with **Output type**.

| Output type | Description |
| --- | --- |
| Table | Writes the results to a managed Unity Catalog table. Set a **Table name** and an **Output location** (catalog and schema), then select a **Write mode**. |
| Materialized view | Publishes the results as a materialized view in Unity Catalog that refreshes when the visual data prep runs. |
| File | Writes the results to a file in a Unity Catalog volume. Select a **File type** of CSV, Excel, or JSON, then set the target volume and file name. |

For a **Table** or **File** output, select how each run writes to the destination with **Write mode**:

| Write mode | Description |
| --- | --- |
| Overwrite | Replaces the existing contents with the results of the current run. This is the default. |
| Append | Adds the results of the current run to the existing rows. |
| Merge | Upserts rows into the target table by matching on the merge keys you specify. Available for table outputs. |

Click **Run** to run the visual data prep and write the results. For a table output, if the table doesn't exist, the operator creates it. Scheduled runs write to the destination using the same write mode.

After an **Output** operator writes a table, materialized view, or file, connect its outgoing port to continue the workflow. For tables, materialized views, and plain single-file outputs, the outgoing port reads directly from the persistent asset that the **Output** operator just wrote. For split outputs, Excel range writes, and files without headers, the outgoing port passes through the input rows.

For file outputs, expand **Advanced** to configure the following options:

- **Split by distinct values**: Select a column to write one file for each distinct value. For Excel output, you can instead write each value to a separate worksheet in one workbook. A run can create up to 50 files or worksheets.
- **Sheet name**: For Excel output, set the target worksheet.
- **Include header row**: Include column names in CSV or Excel output.
- **Cell range**: For Excel output in **Overwrite** mode, set the starting cell and an optional ending cell. Designer preserves formatting outside the range and fails the run if the data doesn't fit a fixed range. You can't combine a cell range with **Split by distinct values**.

Warning

When **Overwrite** mode splits output into files, Designer removes existing files that match the generated name pattern. This can include manually created files with the same pattern in the volume folder.
