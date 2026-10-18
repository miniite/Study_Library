---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_udfs/06_Govern_FILE_columns_with_row_filte"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Process files with UDFs - Govern FILE columns with row filters

[← Generate multiple files with a table UDF (UDTF)](<05_Generate_multiple_files_with_a_tab.md>) · [Register a UDF in Unity Catalog →](<07_Register_a_UDF_in_Unity_Catalog.md>) · section 6/8 of [Process files with UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Process FILE columns with user-defined functions (UDFs) in Python, Scala, and SQL on Azure Databricks: read file bytes, extract image and video metadata, and generate derived files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Govern a `FILE` column with [row filters](<../../27_Unity_Catalog/filters_and_masks/_index.md>) based on the caller's identity or the file's metadata.

### Row filter

A row filter is a UDF that returns a `BOOLEAN`. Rows for which it returns `false` are omitted from query results.

The following row filter keeps only rows with files that reference an Excel spreadsheet, based on the file's `content_type` metadata:

#### SQL

```sql
CREATE FUNCTION excel_only(file FILE)
  RETURN file.content_type IN (
    'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
    'application/vnd.ms-excel');

ALTER TABLE documents SET ROW FILTER excel_only ON (file);
```

#### Python

```python
from pyspark.sql.functions import udf
from pyspark.sql.types import BooleanType, FileRef

@udf(returnType=BooleanType())
def excel_only(file: FileRef) -> bool:
  return file.content_type in (
    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
    "application/vnd.ms-excel")
```

#### Scala

```scala
import org.apache.spark.sql.functions.udf

val excelOnly = udf { (file: FileRef) =>
  Set(
    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
    "application/vnd.ms-excel").contains(file.contentType)
}
```

For more information on applying and managing row filters, including the Catalog Explorer steps and limitations, see [Manually apply row filters and column masks](<../../27_Unity_Catalog/manually_apply/_index.md>).
