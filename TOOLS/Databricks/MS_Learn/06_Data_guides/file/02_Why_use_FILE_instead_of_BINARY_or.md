---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file/02_Why_use_FILE_instead_of_BINARY_or"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILE type and unstructured data - Why use FILE instead of BINARY or STRING

[← FILE metadata and storage](<01_FILE_metadata_and_storage.md>) · [FILE MANAGED and FILE EXTERNAL →](<03_FILE_MANAGED_and_FILE_EXTERNAL.md>) · section 2/4 of [FILE type and unstructured data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - The FILE type in Azure Databricks stores a governed reference to unstructured files. Use it instead of BINARY or STRING for metadata efficiency and UC-governed access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table details the challenges when handling large unstructured files with `BINARY` or `STRING` types:

| Column type | Description | Diagram |
| --- | --- | --- |
| `BINARY` | Materializes the full object for every read, even when you only require metadata such as the file size or path. This results in unnecessary computation and slow queries. | The clips table with the video column stored as BINARY. The raw bytes of each multi-gigabyte video are materialized inline in the column. |
| `STRING` | Stores a file path with no metadata, such as size or version information, and no governed link between the table and the file. If another workload removes the file, the table has stale information. If you remove a table row, the referenced file remains in storage until you remove it manually. | The clips table with the video column stored as a STRING path, such as s3://.../NW-0142. One path no longer resolves to a file in the volume, showing that string paths don't guarantee that files exist and that governance is unlinked. |

### Checksums

The `checksum` field is an integrity token for the file's bytes, of the form `<prefix>:<digest>`. Use it to compare files or verify that a file hasn't changed. Readers ignore a checksum with an unrecognized prefix.

A checksum isn't always available. [`to_file` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_file), [`create_file` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/create_file), and [`copy_file` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/copy_file) populate the checksum when the object store returns an `ETAG`. [`list_files` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/list_files) and [`read_files` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files) don't populate the checksum.

The `checksum` field uses one of the following prefixes:

| Prefix | Digest encoding | Description |
| --- | --- | --- |
| `ETAG` | Opaque | The object store's eTag for the whole file. Supplied verbatim by the store, used only for equality comparison, and not recomputable. |
| `MD5` | Lowercase hex | An MD5 digest (RFC 1321), 32 hex characters. |
| `CRC32` | Lowercase hex | A CRC32 checksum (RFC 2083), 8 hex characters. |
| `CRC32C` | Lowercase hex | A CRC32C checksum (RFC 3385), 8 hex characters. |
| `SHA-256` | Lowercase hex | A SHA-256 digest (RFC 6234), 64 hex characters. |

For example, an MD5 checksum looks like `MD5:d41d8cd98f00b204e9800998ecf8427e`, and an object-store eTag looks like `ETAG:"686897696a7c876b7e"`, including the surrounding double quotes returned by the object store.

### Select between `FILE` and `BINARY`

The following table compares the options for working with unstructured files:

| Column type | Values | Use case |
| --- | --- | --- |
| `FILE` | A governed reference to a file, plus metadata (`uri`, `size`, `content_type`, `checksum`). | Use for managing and processing unstructured files alongside structured data, and passing files to built-in and AI functions. |
| [`BINARY`](<../binary.md>) | The raw bytes of a file, inline in a column. | Use for small objects (up to 64 KB by default) stored directly in the data file. This is useful when you need low metadata overhead and simplified file management. For example, use this to store thumbnails inline with row data. |
