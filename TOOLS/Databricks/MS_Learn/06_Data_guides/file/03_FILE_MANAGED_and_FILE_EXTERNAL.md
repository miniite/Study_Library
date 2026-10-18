---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file/03_FILE_MANAGED_and_FILE_EXTERNAL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILE type and unstructured data - FILE MANAGED and FILE EXTERNAL

[← Why use FILE instead of BINARY or STRING](<02_Why_use_FILE_instead_of_BINARY_or.md>) · [FILE type use cases →](<04_FILE_type_use_cases.md>) · section 3/4 of [FILE type and unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - The FILE type in Azure Databricks stores a governed reference to unstructured files. Use it instead of BINARY or STRING for metadata efficiency and UC-governed access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `FILE` type supports two approaches for managing the files:

- `FILE MANAGED` columns copy files to managed storage. Permissions are simplified and managed through the table. When you delete rows, or update them to reference different files, the unreferenced files become eligible for garbage collection, so the table and its files stay in sync. Use this approach for workloads that access files through a table, such as ML training or retrieval-augmented generation (RAG), and for files ingested from external sources. For ingestion patterns, see [Ingest files as the FILE type](<../file_60335b/_index.md>).
- `FILE EXTERNAL` columns reference existing files in a Unity Catalog volume. The files are secured by Unity Catalog volume permissions, but their lifecycle isn't managed by Unity Catalog, and they aren't copied. Use this approach when you need to reference files without moving data or disrupting tools that read from an existing volume.

Azure Databricks recommends `FILE MANAGED` for workloads that benefit from file-level permissions and built-in compliance: access to each file is governed through the table that references it, and deleting rows makes the referenced files eligible for garbage collection. Use `FILE EXTERNAL` when files must stay at their existing volume paths for tools that read them outside the table.

For queries, there is no difference between managed and external files.

The following diagram shows how the `FILE` type connects your code to files in cloud object storage:

![Diagram of the FILE type architecture. Python, SQL, Scala, and UDF clients work with a single FILE type that reads metadata without fetching file bytes. FILE MANAGED stores files in a FileSpace where access is governed at the table level and deleting rows makes files eligible for garbage collection. FILE EXTERNAL references files at their existing paths in a UC volume, governed by volume permissions. Both modes store files in cloud object storage such as S3, ADLS, or Google Cloud Storage.](<../../_media/file_type_architecture_5b50d9_635026.svg>)

### `FILE MANAGED`

`FILE MANAGED` columns store copies of files in a `FileSpace`, a Unity Catalog volume that you declare for the table to use as managed storage. Their lifecycle is tied to the tables that reference them: deleting rows makes the referenced files eligible for garbage collection, so the table and its files stay in sync.

The following behaviors apply to `FILE MANAGED`:

- Declaring the `FileSpace` requires the `databricks.filespace-preview` table property.
- Reading or writing a managed file requires access to both the table and the volume that backs the `FileSpace`.
- Automatic garbage collection of unreferenced files isn't supported in Beta.

Unstructured files stored in external sources such as SharePoint, Google Drive, OneDrive, and SFTP must be ingested as managed files before you can use them with functions like [`ai_parse_document` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) and [user-defined functions (UDFs)](<../../23_Developers/udf/_index.md>). For ingestion patterns, see [Ingest files as the FILE type](<../file_60335b/_index.md>).

To use managed files, create a table with a `FILE MANAGED` column and declare a volume as the `FileSpace` by setting the `databricks.filespace-preview` table property to a volume path:

```text
'databricks.filespace-preview' = '/Volumes/<catalog>/<schema>/<volume_name>/<optional_path>'
```

For complete examples, see the following `FILE MANAGED` examples.

#### `FILE MANAGED` examples

To create a table with a `FILE MANAGED` column:

```sql
CREATE TABLE reports (id BIGINT, file FILE MANAGED)
  TBLPROPERTIES ('databricks.filespace-preview' = '/Volumes/my_catalog/my_schema/my_managed_volume/');
```

To add a `FILE MANAGED` column to an existing table, set the `databricks.filespace-preview` table property before you add the column, as in the following code:

```sql
ALTER TABLE reports SET TBLPROPERTIES ('databricks.filespace-preview' = '/Volumes/my_catalog/my_schema/my_managed_volume/');

ALTER TABLE reports ADD COLUMN attachment FILE MANAGED;
```

Adding a `FILE MANAGED` column to a table that has no `FileSpace` fails.

#### Delete unreferenced managed files

Because automatic garbage collection isn't supported, delete unreferenced files yourself. The following notebook finds the files in a `FileSpace` that no table version references, and optionally deletes them:

#### FileType garbage collection notebook

[Get notebook](https://docs.databricks.com/notebooks/source/file-type-garbage-collection.html)

### `FILE EXTERNAL`

`FILE EXTERNAL` columns are references to files that already exist in a Unity Catalog volume.

If you have the required privileges on the volume, you can update or delete these files. Databricks recommends that you use immutable files. A table grant exposes the file metadata, but reading the file's bytes also requires the `READ VOLUME` privilege on the underlying volume.

An external file maps each table row to a file at its existing path in a Unity Catalog volume:

![A diagram of a UC volume containing trial files organized under phase folders, mapped to an EXTERNAL FILE column. Each table row references a file by its volume path and adds structured columns such as Cohort and Study Phase.](<../../_media/file_type_external_volume_0313c7_2822e6.png>)

#### `FILE EXTERNAL` examples

To create a table with a `FILE EXTERNAL` column:

```sql
CREATE TABLE documents (id BIGINT, file FILE EXTERNAL);
```

To add a `FILE EXTERNAL` column to an existing table:

```sql
ALTER TABLE documents ADD COLUMN file FILE EXTERNAL;
```

To create and populate a table from a volume, assigning unique IDs to each file:

```sql
CREATE TABLE documents AS
  SELECT monotonically_increasing_id() AS id, file
  FROM list_files('/Volumes/samples/sec/contracts/');
```

### Governance and lifecycle comparison

The following table compares how `FILE MANAGED` and `FILE EXTERNAL` govern file access and handle the file lifecycle:

| Column Type | `FILE MANAGED` | `FILE EXTERNAL` |
| --- | --- | --- |
| File access control | Governed by table and volume permissions, such as `SELECT` on the table and `READ VOLUME` on the volume. | Governed by volume permissions, such as `READ VOLUME`. |
| Lifecycle and garbage collection | Files are tied to the rows that reference them. Deleting those rows makes the files eligible for garbage collection. Automatic garbage collection isn't supported. | You manage files yourself. Deleting a table row doesn't affect the underlying file in the volume. |
