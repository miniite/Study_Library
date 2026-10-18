---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file/01_FILE_metadata_and_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILE type and unstructured data - FILE metadata and storage

[← overview](<_index.md>) · [Why use FILE instead of BINARY or STRING →](<02_Why_use_FILE_instead_of_BINARY_or.md>) · section 1/4 of [FILE type and unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - The FILE type in Azure Databricks stores a governed reference to unstructured files. Use it instead of BINARY or STRING for metadata efficiency and UC-governed access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For each row, the `FILE` type stores metadata and a governed link to the file in storage. A `FILE` value includes `uri`, `size`, `content_type`, and `checksum` metadata fields. Metadata queries don't require full file reads, improving query performance.

You can pass `FILE` values to [AI functions](<../../13_Develop_agents/ai_functions/_index.md>), such as [`ai_parse_document` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document), and to [user-defined functions (UDFs)](<../../23_Developers/udf/_index.md>).

The following diagram shows an example managed `FILE` column, containing path and size metadata and references to the files in storage:

![The clips table with the video column stored as a FILE type, shown as a path and size pair. Arrows link each row to its file in storage, illustrating a governed reference between the table and the files.](<../../_media/file_type_file_c0f455_027c59.png>)

### Metadata and contents access

A `FILE` value has two parts, and access to each is governed differently:

- File metadata (`uri`, `size`, `content_type`, and `checksum`) is stored in the table's own data files. Anyone with `SELECT` on the table can read it.
- File contents stay in storage. Reading them requires access to the file: `READ VOLUME` on the underlying volume for `FILE EXTERNAL`, or access to both the table and the volume that backs the `FileSpace` for `FILE MANAGED`.

Casting a `FILE` value to `BINARY` or `STRING`, passing it to an AI function or UDF, and previewing it in the results table all read file contents. Because the metadata is part of the table, a file's path and size are visible to anyone who can query the table, even without access to the contents.

To preview files in query results, see  [Preview files in FILE columns](<../../09_Data_warehousing/results.md#file-preview>).
