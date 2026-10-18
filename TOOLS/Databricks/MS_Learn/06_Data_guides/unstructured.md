---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unstructured"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with unstructured data

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/unstructured/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to store, govern, and process unstructured data such as documents, images, and audio on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/](https://learn.microsoft.com/en-us/azure/databricks/unstructured/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Store, govern, and process unstructured files, such as documents, images, audio, and video, alongside structured data in Unity Catalog.

## Get started

Try an end-to-end example to see how the pieces fit together.

| Guide | Description |
| --- | --- |
| [FILE functions quickstart](<sql_ref_file_functions_quickstart.md>) | Create a table with a `FILE` column and work with files using `FILE` functions. |
| [Unstructured data tutorial](<unstructured_data_tutorial/_index.md>) | Store, query, process, and share unstructured files using Unity Catalog volumes. |

## Store and reference files

Choose how to store and reference files based on whether you access them by path or as values in a table.

| Approach | Description |
| --- | --- |
| [Unity Catalog volumes](<volumes/_index.md>) | Govern storage for non-tabular files. Upload, organize, and access files in a volume by path. |
| [FILE type](<file/_index.md>) | Reference files and their metadata as first-class values in a table, governed by access to the rows that reference them. For the type definition, see the [FILE type reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type). |
| [Binary data source](<binary.md>) | Store the raw bytes of a file in a `BINARY` column. |
| [Image data source](<image.md>) | Read image files into a DataFrame. |

## Process files

After you store your files in Unity Catalog, extract content, run custom code, and build pipelines.

| Task | Description |
| --- | --- |
| [Parse documents](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) | Extract structured content from documents with `ai_parse_document` and other [AI functions](<../13_Develop_agents/ai_functions/_index.md>). |
| [Process files with UDFs](<file_udfs/_index.md>) | Read file metadata and bytes, and generate new files, using your own code in UDFs. |
| [Ingest files as FILE references](<file_60335b/_index.md>) | Load files into tables as `FILE` references. |
| [Build a file pipeline](<../07_Data_Engineering/tutorial_file_pipelines/_index.md>) | Process files end to end in a pipeline. |
| [Analyze files in volumes with a Genie Agent](<../11_Genie/volumes/_index.md>) | Attach volumes to a Genie Agent so users can ask questions across the files they contain. |

## Govern files

Control who can access files and manage their lifecycle with Unity Catalog.

| Capability | Description |
| --- | --- |
| [Volume access control](<volumes/_index.md>) | Grant privileges on volumes to control who can read and write files by path. |
| [FILE MANAGED lifecycle](<file/_index.md>) | Let Azure Databricks manage the storage and lifecycle of the files that a table references. |
| [Row filters on FILE columns](<file_udfs/_index.md>) | Restrict access to files by applying row filters to the rows that reference them. |
