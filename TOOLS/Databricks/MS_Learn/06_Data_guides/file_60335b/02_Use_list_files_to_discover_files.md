---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_60335b/02_Use_list_files_to_discover_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ingestion/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest files as the FILE type - Use `list_files` to discover files

[← Storage modes](<01_Storage_modes.md>) · [Ingest files as FILE references →](<03_Ingest_files_as_FILE_references.md>) · section 2/5 of [Ingest files as the FILE type](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Ingest unstructured files such as documents, images, and audio into Azure Databricks tables as FILE references using SQL, table-valued functions, and Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ingestion/file](https://learn.microsoft.com/en-us/azure/databricks/ingestion/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the [`list_files` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/list_files) table-valued function to discover the files available at a path. It returns one row per file with its `path`, `size`, `modification_time`, and a `FILE` reference:

```sql
SELECT * FROM list_files('/Volumes/my_catalog/my_schema/raw_files/');
```

To discover files in a source that requires a Unity Catalog connection, such as SharePoint, Google Drive, or SFTP, add the `connection` parameter:

```sql
SELECT * FROM list_files('https://example.sharepoint.com/sites/my-site/', connection => 'my_sharepoint_connection');
```

`list_files` discovers files recursively by default. To learn more, see [`list_files` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/list_files).
