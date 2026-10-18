---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_file_pipelines/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-file-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a file-processing pipeline with the FILE type - Requirements

[← overview](<_index.md>) · [Create the file-processing pipeline →](<02_Create_the_file_processing_pipelin.md>) · section 1/3 of [Tutorial: Build a file-processing pipeline with the FILE type](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Build a medallion pipeline that ingests SEC contract PDFs as FILE references, then parses, classifies, and extracts fields with AI functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-file-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-file-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you must meet the following requirements:

- Be logged in to a Azure Databricks workspace with [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) enabled.
- Have the `FILE` type enabled for your workspace. Workspace admins can enable it from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
- Have permissions to create tables in a schema and to create a pipeline.
- Have a Unity Catalog volume that you can write to. You declare this volume as the bronze table's `FileSpace`, and Unity Catalog copies the ingested files into it as managed storage.
- Use the Preview channel.

The `samples.sec.contracts` dataset is available in all workspaces by default. This tutorial stores the ingested PDFs as `FILE MANAGED` references: Unity Catalog copies each file into the volume you declare as the table's `FileSpace` and manages it with the table, so deleting rows makes the referenced files eligible for garbage collection and the table and its files stay in sync. To adapt the pipeline to your own PDFs, point the source path at a volume that contains your files. For other ingestion options, see [Ingest files as the FILE type](<../../06_Data_guides/file_60335b/_index.md>).
