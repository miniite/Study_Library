---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_udfs/01_Read_file_metadata_in_a_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Process files with UDFs - Read file metadata in a UDF

[← overview](<_index.md>) · [Read file contents in a UDF →](<02_Read_file_contents_in_a_UDF.md>) · section 1/8 of [Process files with UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Process FILE columns with user-defined functions (UDFs) in Python, Scala, and SQL on Azure Databricks: read file bytes, extract image and video metadata, and generate derived files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A `FILE` value has metadata fields that you can read without opening the file. The following table contains the available fields:

| Accessor | Description |
| --- | --- |
| `uri` | The URI of the file. |
| `offset` | An offset into the file, in bytes. |
| `size` | The size of the file, in bytes. |
| `content_type` | The MIME type of the file, when known. |
| `checksum` | A checksum used to identify the file version, as `<algorithm>:<value>`. |

Access these fields with dot notation on the `FILE` value, as shown in the following code:

### Python

```python
from pyspark.sql.functions import col, udf
from pyspark.sql.types import BooleanType, FileRef

@udf(returnType=BooleanType())
def is_large_image(file: FileRef) -> bool:
  return file.content_type.startswith("image/") and file.size > 5_000_000

spark.read.table("documents").select(col("file").uri, is_large_image(col("file"))).display()
```

### Scala

```scala
import org.apache.spark.sql.functions.{col, udf}

val isLargeImage = udf { (file: FileRef) =>
  file.contentType.startsWith("image/") && file.size > 5000000L
}

spark.read.table("documents").select(col("file.uri"), isLargeImage(col("file"))).display()
```

### SQL

```sql
SELECT file.uri, file.content_type, file.size
  FROM documents
  WHERE file.content_type LIKE 'image/%'
    AND file.size > 5000000;
```
