---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/file_udfs/07_Register_a_UDF_in_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Process files with UDFs - Register a UDF in Unity Catalog

[← Govern FILE columns with row filters](<06_Govern_FILE_columns_with_row_filte.md>) · [Next steps →](<08_Next_steps.md>) · section 7/8 of [Process files with UDFs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Process FILE columns with user-defined functions (UDFs) in Python, Scala, and SQL on Azure Databricks: read file bytes, extract image and video metadata, and generate derived files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs](https://learn.microsoft.com/en-us/azure/databricks/unstructured/file-udfs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Register a file-processing UDF in Unity Catalog to govern it with catalog permissions and reuse it across notebooks, queries, and users. Registering and running a UDF requires the following privileges:

- To create a UDF: `USAGE` and `CREATE` on the schema, and `USAGE` on the catalog.
- To run a UDF: `EXECUTE` on the UDF, and `USAGE` on the schema and catalog.

The following example registers a SQL UDF that returns a file's extension, then calls the UDF to create a new column:

```sql
CREATE FUNCTION my_catalog.my_schema.file_extension(file FILE)
  RETURNS STRING
  RETURN lower(element_at(split(file.uri, '\\.'), -1));

SELECT file.uri, my_catalog.my_schema.file_extension(file) AS extension
  FROM documents;
```

To register a Python or Scala UDF in Unity Catalog, see [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../../23_Developers/unity_catalog/_index.md>) and [Python user-defined table functions (UDTFs) in Unity Catalog](<../../23_Developers/udtf_unity_catalog/_index.md>).
