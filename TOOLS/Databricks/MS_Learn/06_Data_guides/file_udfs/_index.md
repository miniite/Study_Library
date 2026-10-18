---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_udfs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Process files with UDFs

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs)

<!-- explainer:start -->
> **From Microsoft Learn** - Process FILE columns with user-defined functions (UDFs) in Python, Scala, and SQL on Azure Databricks: read file bytes, extract image and video metadata, and generate derived files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Use a user-defined function (UDF) to process the files referenced by a [`FILE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type) column with your own code and libraries. The UDF receives each `FILE` value as a language-native file reference. In Python, that reference is a [`FileRef`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/file-type) object that you can import from `pyspark.sql.types`. The UDF can read the file's bytes or open it as a local path, then return a metadata value, a derived file, or transformed output.

This page shows file-processing UDFs in Python, Scala, and SQL. For the `FILE` type reference, see [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type). For general UDF authoring, see [Python scalar user-defined functions (UDFs)](<../../23_Developers/python_e51cb7/_index.md>), [Session-scoped Scala and Java UDFs](<../../23_Developers/scala_344b6f/_index.md>), and [Python user-defined table functions (UDTFs)](<../../23_Developers/python_udtf/_index.md>).

## Sections (read in order)

1. [Read file metadata in a UDF](<01_Read_file_metadata_in_a_UDF.md>)
2. [Read file contents in a UDF](<02_Read_file_contents_in_a_UDF.md>)
3. [Extract image dimensions](<03_Extract_image_dimensions.md>)
4. [Detect a file's type from its bytes](<04_Detect_a_file_s_type_from_its_byte.md>)
5. [Generate multiple files with a table UDF (UDTF)](<05_Generate_multiple_files_with_a_tab.md>)
6. [Govern FILE columns with row filters](<06_Govern_FILE_columns_with_row_filte.md>)
7. [Register a UDF in Unity Catalog](<07_Register_a_UDF_in_Unity_Catalog.md>)
8. [Next steps](<08_Next_steps.md>)
