---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILE type and unstructured data

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file)

<!-- explainer:start -->
> **From Microsoft Learn** - The FILE type in Azure Databricks stores a governed reference to unstructured files. Use it instead of BINARY or STRING for metadata efficiency and UC-governed access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The `FILE` type stores a governed reference to an unstructured file, with metadata such as path and size. Use `FILE` columns in Unity Catalog to store documents, images, and audio alongside structured data.

With `FILE MANAGED` columns, Unity Catalog stores copies of the files and manages them with the table: deleting rows makes the referenced files eligible for garbage collection, so the table and its files stay in sync.

For the type reference, see [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type).

The following diagram shows a `FILE` column named `video` that references driving clips alongside structured columns such as route, scene description, and hazard label:

![A table of driving clips where the video column is a FILE type. Each row pairs structured columns (clip ID, route, scene description, hazard label, and an embedding) with a video file reference that shows a thumbnail and a size such as 1.8 GB.](<../../_media/file_type_videos_example_91a02d_a1fdf6.png>)

## Sections (read in order)

1. [FILE metadata and storage](<01_FILE_metadata_and_storage.md>)
2. [Why use FILE instead of BINARY or STRING](<02_Why_use_FILE_instead_of_BINARY_or.md>)
3. [FILE MANAGED and FILE EXTERNAL](<03_FILE_MANAGED_and_FILE_EXTERNAL.md>)
4. [FILE type use cases](<04_FILE_type_use_cases.md>)
