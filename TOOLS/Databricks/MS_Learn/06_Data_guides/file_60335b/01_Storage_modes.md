---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_60335b/01_Storage_modes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ingestion/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest files as the FILE type - Storage modes

[← overview](<_index.md>) · [Use `list_files` to discover files →](<02_Use_list_files_to_discover_files.md>) · section 1/5 of [Ingest files as the FILE type](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Ingest unstructured files such as documents, images, and audio into Azure Databricks tables as FILE references using SQL, table-valued functions, and Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ingestion/file](https://learn.microsoft.com/en-us/azure/databricks/ingestion/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A `FILE` reference can be stored in one of two modes:

- `FILE MANAGED` stores copies of files in Unity Catalog-managed storage: permissions are managed through the table, and deleting rows makes the referenced files eligible for garbage collection, so the table and its files stay in sync. Files from sources outside of volumes, such as SharePoint, Google Drive, or SFTP, must be ingested and stored as `FILE MANAGED`.
- `FILE EXTERNAL` references files that already exist in a Unity Catalog volume. Databricks doesn't support storing `FILE EXTERNAL` references for files stored outside volumes.

Azure Databricks recommends `FILE MANAGED` for workloads that benefit from file-level permissions and built-in compliance. For a comparison of governance and lifecycle behavior, see [FILE type and unstructured data](<../file/_index.md>).
