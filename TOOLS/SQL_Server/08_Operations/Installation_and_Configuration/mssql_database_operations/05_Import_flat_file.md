---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/mssql_database_operations/05_Import_flat_file"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database operations - Import flat file

[← Restore database](<04_Restore_database.md>) · [Related content →](<06_Related_content.md>) · section 5/6 of [Database operations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to manage databases, search objects, back up and restore databases, and import flat files using the MSSQL extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations](https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-database-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Import Flat File feature provides a guided wizard that creates a new SQL Server table and populates it with data from a structured text file.

### Supported file types

Currently, the following text-based flat files are supported:

- `.csv`: Comma-separated values
- `.txt`: Delimited or fixed-width text files

> **Note**
> File formats such as Excel (`.xlsx`), JSON, XML, or Parquet aren't currently supported.

### Start the import

1. In the **Connections** view, expand your SQL Server connection and then expand **Databases**.

1. Right-click the database where you want to create the table.

1. Select **Import flat file**.

   ![Screenshot of the Import flat file option in the Object Explorer context menu.](<../../../_media/flat_file_import_entry_1cdae2.png>)

### Step 1: Specify input file

In the first step, define where the data is imported and how the new table is created.

- **Database**: Select the target database.
- **Location of the file to be imported**: Enter the local file path or use **Browse** to select a file.
- **New Table Name**: Specify the name of the table to create.
- **Table Schema**: Choose the schema (for example, `dbo`).

Select **Next** to continue.

![Screenshot of the Import File wizard Step 1 showing input file configuration.](<../../../_media/flat_file_dialog_3595e3.png>)

### Step 2: Preview data

The wizard analyzes the input file and generates a preview of the data. It automatically infers column names and data types. Use this step to validate column alignment, delimiters, and data formatting.

Select **Next** if the preview looks correct. If not, go back and verify the input file.

![Screenshot of the Import File wizard Step 2 showing a data preview with inferred columns.](<../../../_media/flat_file_preview_f99f52.png>)

### Step 3: Modify columns

Fine-tune the table schema before importing. For each column, you can:

- Edit the **Column Name**.
- Change the **Data Type** (for example, **nvarchar**, **float**, **tinyint**).
- Mark a column as a **Primary Key**.
- Configure **Allow Nulls**.

Select **Import Data** to create the table and import the data.

![Screenshot of the Import File wizard Step 3 showing column modification options.](<../../../_media/flat_file_modify_cf0d50.png>)

## Feedback and support

If you have ideas, feedback, or want to engage with the community, join the discussion at <https://aka.ms/vscode-mssql-discussions>. To report a bug, visit <https://aka.ms/vscode-mssql-bug>. To request a new feature, go to <https://aka.ms/vscode-mssql-feature-request>.
