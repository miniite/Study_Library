---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_udfs/04_Detect_a_file_s_type_from_its_byte"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Process files with UDFs - Detect a file's type from its bytes

[← Extract image dimensions](<03_Extract_image_dimensions.md>) · [Generate multiple files with a table UDF (UDTF) →](<05_Generate_multiple_files_with_a_tab.md>) · section 4/8 of [Process files with UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Process FILE columns with user-defined functions (UDFs) in Python, Scala, and SQL on Azure Databricks: read file bytes, extract image and video metadata, and generate derived files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following UDF reads only the first eight bytes of each file with `open()` and detects the file type from its magic number, without materializing the whole file:

### Python

```python
from pyspark.sql.functions import col, udf
from pyspark.sql.types import FileRef, StringType

@udf(returnType=StringType())
def file_signature(file: FileRef) -> str:
  with file.open() as f:
    header = f.read(8)
  if header.startswith(b"%PDF"):
    return "pdf"
  if header.startswith(b"\x89PNG"):
    return "png"
  if header.startswith(b"\xff\xd8\xff"):
    return "jpeg"
  return "unknown"

spark.read.table("documents").select(col("file").uri, file_signature(col("file"))).display()
```

### Scala

```scala
import org.apache.spark.sql.functions.{col, udf}

val fileSignature = udf { (file: FileRef) =>
  // open() returns a java.io.InputStream.
  val stream = file.open()
  try {
    val header = new Array[Byte](8)
    val n = stream.read(header)
    if (n >= 4 && header(0) == '%' && header(1) == 'P' && header(2) == 'D' && header(3) == 'F') "pdf"
    else if (n >= 4 && header(0) == 0x89.toByte && header(1) == 'P' && header(2) == 'N' && header(3) == 'G') "png"
    else if (n >= 3 && header(0) == 0xFF.toByte && header(1) == 0xD8.toByte && header(2) == 0xFF.toByte) "jpeg"
    else "unknown"
  } finally {
    stream.close()
  }
}

spark.read.table("documents").select(col("file.uri"), fileSignature(col("file"))).display()
```
