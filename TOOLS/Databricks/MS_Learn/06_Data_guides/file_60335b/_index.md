---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_60335b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ingestion/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest files as the FILE type

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ingestion/file)

<!-- explainer:start -->
> **From Microsoft Learn** - Ingest unstructured files such as documents, images, and audio into Azure Databricks tables as FILE references using SQL, table-valued functions, and Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ingestion/file](https://learn.microsoft.com/en-us/azure/databricks/ingestion/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The `FILE` type stores and queries references to unstructured files (documents, images, and audio) in tables. This page shows how to discover files, ingest them as `FILE` references, and incrementally ingest new files as they arrive.

For the reference on the `FILE` type, see [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type). For an overview of approaches for ingesting unstructured data, see [FILE type and unstructured data](<../file/_index.md>).

Note

`FILE` columns don't have a defined ordering. You can't use a `FILE` column as a partitioning column, a clustering column, or a Z-order key. For more information, see [Limits](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type#limits).

## Sections (read in order)

1. [Storage modes](<01_Storage_modes.md>)
2. [Use `list_files` to discover files](<02_Use_list_files_to_discover_files.md>)
3. [Ingest files as FILE references](<03_Ingest_files_as_FILE_references.md>)
4. [Use pipelines to incrementally ingest new files](<04_Use_pipelines_to_incrementally_ing.md>)
5. [Convert inline binary data to FILE references](<05_Convert_inline_binary_data_to_FILE.md>)
