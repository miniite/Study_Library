---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unstructured_data_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with unstructured data in volumes

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to store, query, process, and share unstructured data files using Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial](https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows you how to store, query, and process unstructured data files using Unity Catalog volumes. You'll learn how to upload files, query metadata, process files with AI functions, apply access control, and share volumes with other organizations. Where possible, instructions for working through this tutorial using the Catalog Explorer UI have been included. If no **Catalog Explorer** option is shown, use the provided Python or SQL commands.

For a complete overview of volume capabilities and use cases, see [What are Unity Catalog volumes?](<../volumes/_index.md>).

Note

This tutorial uses AI functions to process files by path. Available in Beta, the `FILE` type allows you to store file references and metadata as column values in a table. See [FILE type and unstructured data](<../file/_index.md>).

## Sections (read in order)

1. [Requirements + Step 1: Create a volume](<01_Requirements_Step_1_Create_a_volum.md>)
2. [Step 2: Upload files](<02_Step_2_Upload_files.md>)
3. [Step 3: Query file metadata](<03_Step_3_Query_file_metadata.md>)
4. [Step 4: Query and process files](<04_Step_4_Query_and_process_files.md>)
5. [Step 5: Apply access control](<05_Step_5_Apply_access_control.md>)
6. [Step 6: Set up incremental ingestion](<06_Step_6_Set_up_incremental_ingestio.md>)
7. [Step 7: Share files with OpenSharing](<07_Step_7_Share_files_with_OpenSharin.md>)
8. [Additional resources](<08_Additional_resources.md>)
