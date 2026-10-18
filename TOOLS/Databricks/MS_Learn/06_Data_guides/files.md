---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Explore storage and find data files

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/discover/files)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to explore data directories in Unity Catalog volumes and other cloud object storage locations to discover files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/files](https://learn.microsoft.com/en-us/azure/databricks/discover/files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page focuses on finding and exploring directories and data files managed with Unity Catalog volumes, including UI-based instructions for exploring volumes with Catalog Explorer. It includes examples for programmatic exploration of data in cloud object storage using volume paths and cloud URIs.

Databricks recommends using volumes to manage access to data in cloud object storage. For more information on connecting to data in cloud object storage, see [Connect to data sources and external services](<connect.md>).

For a full walkthrough of how to interact with files in all locations, see [Work with files on Azure Databricks](<files_9adc0c/_index.md>).

Important

When searching for **Files** in the workspace UI, you might discover data files stored as workspace files. Databricks recommends using workspace files primarily for code (such as scripts and libraries), init scripts, or configuration files. You should ideally limit data stored as workspace files to small datasets that might be used for tasks such as testing during development and QA. See [What are workspace files?](<workspace.md>).

## Comparing volumes and legacy cloud object storage configurations

When you use volumes to manage access to data in cloud object storage, you can only use the volumes path to access data, and these paths are available with all Unity Catalog-enabled compute. You cannot register data files backing Unity Catalog tables using volumes. Databricks recommends using table names instead of file paths to interact with structured data registered as Unity Catalog tables. See [Path rules and access in Unity Catalog volumes](<paths.md>).

If you use a legacy method for configuring access to data in cloud object storage, Azure Databricks reverts to legacy table ACLs permissions. Users wishing to access data using cloud URIs from SQL warehouses or compute configured with standard access mode (formerly shared) require the `ANY FILE` permission. See [Hive metastore table access control (legacy)](<../27_Unity_Catalog/table_acls.md>).

Azure Databricks provides several APIs for listing files in cloud object storage. Most examples in this article focus on using volumes. For examples on interacting with data on object storage configured without volumes, see [List files with URIs](#uri).

## Explore volumes

You can use Catalog Explorer to explore data in volumes and review the details of a volume. You are only able to see volumes that you have permissions to read, so you can query all data discovered this way.

You can use SQL to explore volumes and their metadata. To list files in volumes, you can use SQL, the `%fs` magic command, or Databricks utilities. When interacting with data in volumes, you use the path provided by Unity Catalog, which always has the following format:

```
/Volumes/catalog_name/schema_name/volume_name/path/to/data
```

### Display volumes

#### SQL

Run the following command to see a list of volumes in a given schema.

```sql
SHOW VOLUMES IN catalog_name.schema_name;
```

See [SHOW VOLUMES](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-volumes).

#### Catalog Explorer

To display volumes in a given schema with Catalog Explorer, do the following:

1. Select the ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** icon.
2. Select a catalog.
3. Select a schema.
4. Click **Volumes** to expand all volumes in the schema.

Note

If no volumes are registered to a schema, the **Volumes** option is not displayed. Instead, you see a list of available tables.

### See volume details

#### SQL

Run the following command to describe a volume.

```sql
DESCRIBE VOLUME volume_name
```

See [DESCRIBE VOLUME](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-volume).

#### Catalog Explorer

Click the volume name and select the **Details** tab to review volume details.

### See files in volumes

#### SQL

Run the following command to list the files in a volume.

```sql
LIST '/Volumes/catalog_name/schema_name/volume_name/'
```

#### Catalog Explorer

Click the volume name and select the **Details** tab to review volume details.

#### %fs

Run the following command to list the files in a volume.

```
%fs ls /Volumes/catalog_name/schema_name/volume_name/
```

#### Databricks utilities

Run the following command to list the files in a volume.

```python
dbutils.fs.ls("/Volumes/catalog_name/schema_name/volume_name/")
```

### Preview files in volumes

Click on the name of a file in a volume from Catalog Explorer to see a preview of the file.

Important

Users must have the `READ VOLUME` permission on the containing volume to preview files.

Text files display contents in plain text.

Supported image files render images.

The preview experience attempts to provide syntax highlighting for files such as `.yml`, `.yaml`, and `.json`.

Note

Previews might fail to render correctly if files are corrupted, contents are malformed, or the wrong extension is used.

The following file formats are supported:

- **Image files**: jpg, jpeg, png, gif, bmp, webp, ico
- **Vector image files**: svg
- **Text files**: txt, log, md
- **Video files**: mp4, webm, ogg, mov, avi, mkv, m4v (other file types might be supported, [depending on your browser](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats))
- **Audio files**: mp3, wav, m4a, flac, aac, wma (other file types might be supported [depending on your browser](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats))
- **Semi-structured data files**: json, csv
- **Configuration files**: yaml, yml
- **Document files**: pdf
- **Spreadsheet files**: xls, xlsx
- **Columnar data files**: parquet

#### Limitations

Spreadsheet previews have the following limitations:

- Files larger than 1 MB can't be previewed.
- Files that use the ZIP64 format can't be previewed. Catalog Explorer shows a warning instead of the preview.
- The preview shows up to the first 1,000 rows of the selected sheet.

## List files with URIs

You can query cloud object storage configured with methods other than volumes using URIs. You must be connected to compute with privileges to access the cloud location. The `ANY FILE` permission is required on SQL warehouses and compute configured with standard access mode (formerly shared access mode).

Note

URI access to object storage configured with volumes is not supported. You cannot use Catalog Explorer to review the contents of object storage not configured with volumes.

The following examples include example URIs for data stored with Azure Data Lake Storage, S3, and GCS.

### SQL

Run the following command to list files in cloud object storage.

```sql
-- ADLS 2
LIST 'abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/data'

-- S3
LIST 's3://bucket-name/path/to/data'

-- GCS
LIST 'gs://bucket-name/path/to/data'
```

### %fs

Run the following command to list files in cloud object storage.

```
# ADLS 2
%fs ls abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/data

# S3
%fs ls s3://bucket-name/path/to/data

# GCS
%fs ls gs://bucket-name/path/to/data
```

### Databricks utilities

Run the following command to list files in cloud object storage.

```python
# ADLS 2
dbutils.fs.ls("abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/data")

# S3
dbutils.fs.ls("s3://bucket-name/path/to/data")

# GCS
dbutils.fs.ls("bucket-name/path/to/data")
```
