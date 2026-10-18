---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file/04_FILE_type_use_cases"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILE type and unstructured data - FILE type use cases

[← FILE MANAGED and FILE EXTERNAL](<03_FILE_MANAGED_and_FILE_EXTERNAL.md>) · [overview ↑](<_index.md>) · section 4/4 of [FILE type and unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - The FILE type in Azure Databricks stores a governed reference to unstructured files. Use it instead of BINARY or STRING for metadata efficiency and UC-governed access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both managed and external `FILE` types address the following challenges for use cases using unstructured data:

| Challenge | Supported `FILE` type | Benefits |
| --- | --- | --- |
| Files too large to store inline as `BINARY` | `FILE MANAGED` or `FILE EXTERNAL` | A `FILE` column stores a reference, so a file is read only when an AI function or UDF processes it. This avoids materializing large objects inline in the table. |
| Disconnected lifecycle and governance between the file system and the table | `FILE MANAGED` | Azure Databricks ties each file's lifecycle to the table, so deleting rows makes the files eligible for cleanup instead of leaving orphaned files in storage. |
| Concurrent workloads that require files to stay in the same location | `FILE EXTERNAL` | Files stay at their existing volume paths, unaffected by the table lifecycle, so other tools that read the same files aren't disrupted. |

## Next steps

- [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type)
- [Ingest files as the FILE type](<../file_60335b/_index.md>)
- [Tutorial: Build a file-processing pipeline with the FILE type](<../../07_Data_Engineering/tutorial_file_pipelines/_index.md>)
- [`ai_parse_document` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document)
