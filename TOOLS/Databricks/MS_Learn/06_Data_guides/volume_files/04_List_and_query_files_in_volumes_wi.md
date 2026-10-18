---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volume_files/04_List_and_query_files_in_volumes_wi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files in Unity Catalog volumes - List and query files in volumes with SQL

[← Programmatically work with files in volumes](<03_Programmatically_work_with_files_i.md>) · [Manage files in volumes from external tools →](<05_Manage_files_in_volumes_from_exter.md>) · section 4/6 of [Work with files in Unity Catalog volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about how to manage files in Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the [`read_files` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files) SQL function to list files in a volume and query their metadata. This is useful for discovering files, filtering by file properties, and preparing files for processing with [AI functions](<../../13_Develop_agents/ai_functions/_index.md>).

When using `READ_FILES` with `format => "binaryFile"`, the function returns a table with the following columns:

- `path`: The full file path
- `modificationTime`: The last modification timestamp
- `length`: The file size in bytes
- `content`: The raw file content as binary data

You can also select the `_metadata` column to access additional file information, including `file_path`, `file_name`, `file_size`, and `file_modification_time`.

### List all files in a volume

The following example lists all files in a volume, excluding the binary content:

```sql
SELECT
  * EXCEPT (content),
  _metadata
FROM read_files(
  "/Volumes/<catalog>/<schema>/<volume>",
  format => "binaryFile"
);
```

### Filter files by type and size

The following example filters for image files between 20 KB and 1 MB:

```sql
SELECT * EXCEPT (content), _metadata
FROM read_files(
  "/Volumes/my_catalog/my_schema/my_volume",
  format => "binaryFile",
  fileNamePattern => "*.{jpg,jpeg,png,JPG,JPEG,PNG}"
)
WHERE _metadata.file_size BETWEEN 20000 AND 1000000;
```

### Filter files by modification time

The following example finds PDF files modified in the last day:

```sql
SELECT * EXCEPT (content), _metadata
FROM read_files(
  "/Volumes/my_catalog/my_schema/my_volume",
  format => "binaryFile",
  fileNamePattern => "*.{pdf,PDF}"
)
WHERE modificationTime >= current_timestamp() - INTERVAL 1 DAY;
```

### Process images with AI functions

The following example uses the [`ai_query` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query) function to generate descriptions for image files:

```sql
SELECT
  path AS file_path,
  ai_query(
    'system.ai.llama-4-maverick',
    'Describe this image in ten words or less: ',
    files => content
  ) AS result
FROM read_files(
  "/Volumes/my_catalog/my_schema/my_volume",
  format => "binaryFile",
  fileNamePattern => "*.{jpg,jpeg,png}"
)
WHERE _metadata.file_size < 1000000
  AND _metadata.file_name LIKE '%robots%';
```

### Parse documents with AI functions

The following example uses the [`ai_parse_document` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) function to extract structured data from PDF receipts:

```sql
SELECT
  path AS file_path,
  ai_parse_document(content, map('version', '2.0')) AS result
FROM read_files(
  "/Volumes/main/public/my_files/",
  format => "binaryFile",
  fileNamePattern => "*.{pdf,PDF}"
)
WHERE _metadata.file_name ILIKE '%receipt%';
```
