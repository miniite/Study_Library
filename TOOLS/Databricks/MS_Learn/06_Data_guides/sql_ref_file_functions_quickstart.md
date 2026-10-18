---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sql_ref_file_functions_quickstart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-file-functions-quickstart"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILE functions quickstart

**Learn page** · `language-reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-file-functions-quickstart)

<!-- explainer:start -->
> **From Microsoft Learn** - Overview of the FILE type and its functions for working with unstructured files in Databricks SQL and Databricks Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-file-functions-quickstart](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-file-functions-quickstart); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The `FILE` type represents unstructured files such as documents, images, and audio. Built-in SQL functions create, copy, and read files as `FILE` references.

This page summarizes these functions with reference examples for common operations, such as:

- Listing files in a Unity Catalog volume as `FILE` references with [`list_files`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/list_files).
- Reading file metadata, such as `size` and `checksum` (used to identify the file version).
- Filtering files by their metadata.
- Parsing document content with [`ai_parse_document`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document).

For the type reference, see [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type).

For a conceptual overview, see [FILE type and unstructured data](<file/_index.md>).

## Requirements

- These examples use the `samples.sec.contracts` dataset, a collection of SEC-filed contract PDFs available in all workspaces by default. To use your own files, point the path at a Unity Catalog volume that contains them.

## Examples

### List files and capture references

To list the files at a path and save the `FILE` references in a table, use [`list_files` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/list_files):

```sql
CREATE TABLE documents AS
  SELECT path, size, modification_time, file
  FROM list_files('/Volumes/samples/sec/contracts/');
```

### Read file metadata

To read the `uri`, `size`, `content_type`, and `checksum` fields of a `FILE` value, use dot notation:

```sql
SELECT file.uri, file.size, file.content_type, file.checksum
  FROM documents;
```

### Filter files by metadata

To filter rows using file metadata, such as path and size:

```sql
SELECT file.uri
  FROM documents
  WHERE file.uri ILIKE '%.pdf'
    AND file.size > 100000;
```

### Parse document content

To extract structured content from a document, pass a `FILE` value to [`ai_parse_document` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document):

```sql
SELECT file.uri, ai_parse_document(file) AS parsed
  FROM documents
  WHERE file.uri ILIKE '%.pdf';
```

## Example notebook

The following notebook runs all of the preceding examples against the `samples.sec.contracts` dataset:

#### FILE functions quickstart notebook

[Get notebook](https://docs.databricks.com/notebooks/source/file-functions-quickstart.html)

## Next steps

- [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type)
- [Ingest files as the FILE type](<file_60335b/_index.md>)
- [Tutorial: Build a file-processing pipeline with the FILE type](<../07_Data_Engineering/tutorial_file_pipelines/_index.md>)
