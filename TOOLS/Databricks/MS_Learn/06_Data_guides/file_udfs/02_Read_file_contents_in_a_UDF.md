---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_udfs/02_Read_file_contents_in_a_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Process files with UDFs - Read file contents in a UDF

[← Read file metadata in a UDF](<01_Read_file_metadata_in_a_UDF.md>) · [Extract image dimensions →](<03_Extract_image_dimensions.md>) · section 2/8 of [Process files with UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Process FILE columns with user-defined functions (UDFs) in Python, Scala, and SQL on Azure Databricks: read file bytes, extract image and video metadata, and generate derived files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A `FILE` value has two methods for reading the underlying file:

- `as_local_file()`: Returns a local path that you can pass to any library that accepts a file path, such as an image or media library.
- `open()`: Returns a binary stream that reads only the bytes you request, instead of materializing the whole file.

Both require Azure Databricks compute (a notebook or UDF worker) and aren't available on a Azure Databricks Connect client. You can declare `FILE` as a UDF parameter or return type in Python, Scala, and SQL UDFs. For the full API, see [FileType](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/file-type).

Note

A UDF registered in Unity Catalog (`CREATE FUNCTION`) can read a `FILE`'s metadata, but not its contents, and it can't create files. Use a session-scoped UDF to read a file's contents (`open`, `as_local_file`) or create one (`from_bytes`, `from_local_file`).
