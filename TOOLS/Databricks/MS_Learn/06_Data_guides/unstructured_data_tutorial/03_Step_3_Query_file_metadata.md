---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unstructured_data_tutorial/03_Step_3_Query_file_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with unstructured data in volumes - Step 3: Query file metadata

[← Step 2: Upload files](<02_Step_2_Upload_files.md>) · [Step 4: Query and process files →](<04_Step_4_Query_and_process_files.md>) · section 3/8 of [Work with unstructured data in volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to store, query, process, and share unstructured data files using Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial](https://learn.microsoft.com/en-us/azure/databricks/volumes/unstructured-data-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query file information to understand what's in your volume. For more querying patterns, see [List and query files in volumes with SQL](<../volume_files/04_List_and_query_files_in_volumes_wi.md#list-and-query-files-in-volumes-with-sql>).

### Step 3.1: Show file metadata

#### SQL

```sql
SELECT
  path,
  _metadata.file_name,
  _metadata.file_size,
  _metadata.file_modification_time
FROM read_files(
  '/Volumes/unstructured_data_lab/raw/files_volume/',
  format => 'binaryFile'
);
```

#### Python

```python
df = (
    spark.read
    .format("binaryFile")
    .option("recursiveFileLookup", "true")
    .load("/Volumes/unstructured_data_lab/raw/files_volume/")
)

df.select("path", "modificationTime", "length").show(truncate=False)
```

#### Catalog Explorer

The volume page in Catalog Explorer shows each file's **Name** (including the extension), **Size**, and **Last modified** date.
