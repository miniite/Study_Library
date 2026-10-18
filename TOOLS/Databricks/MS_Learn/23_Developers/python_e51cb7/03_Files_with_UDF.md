---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_e51cb7/03_Files_with_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python scalar user-defined functions (UDFs) - Files with UDF

[← Variants with UDF](<02_Variants_with_UDF.md>) · [Evaluation order and null checking →](<04_Evaluation_order_and_null_checking.md>) · section 3/6 of [Python scalar user-defined functions (UDFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Register and invoke Python scalar UDFs in Azure Databricks, including service credentials, secrets, named handlers, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python](https://learn.microsoft.com/en-us/azure/databricks/udf/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The PySpark type for a file is `FileType`. Use it as a parameter or return type in a UDF, either as a top-level type or nested. For the type, its nesting rules, and the `FileRef` API, see [FileType](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/file-type).

To read a file's contents in a UDF, call `file.as_local_file()` to get a local path you can open, or `file.open()` to read its bytes as a stream. For examples in Python, Scala, and SQL, including image processing, file-type detection, and video frame extraction, see [Process files with UDFs](<../../06_Data_guides/file_udfs/_index.md>). For the type reference, see [`FILE` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type).

A UDF registered in Unity Catalog (`CREATE FUNCTION`) can read a `FILE`'s metadata, but not its contents, and it can't create files. Use a session-scoped UDF to read a file's contents (`open`, `as_local_file`) or create one (`from_bytes`, `from_local_file`).

In the UDF body, each `FILE` value is a [`FileRef`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/file-type) object:

```python
from pyspark.sql.functions import col, udf
from pyspark.sql.types import FileRef, StringType

@udf(returnType=StringType())
def file_content_type(file: FileRef) -> str:
  return file.content_type

df = spark.table("documents")
display(df.select(col("file").uri, file_content_type(col("file"))))
```
