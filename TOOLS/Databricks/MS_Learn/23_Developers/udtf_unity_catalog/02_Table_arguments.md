---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udtf_unity_catalog/02_Table_arguments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) in Unity Catalog - Table arguments

[← Requirements + Create a UDTF in Unity Catalog](<01_Requirements_Create_a_UDTF_in_Unit.md>) · [Compute a dynamic output schema (polymorphic UDTFs) →](<03_Compute_a_dynamic_output_schema_po.md>) · section 2/11 of [Python user-defined table functions (UDTFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Learn how to register Python user-defined table functions (UDTFs) in Unity Catalog on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

TABLE arguments are supported in Databricks Runtime 17.2 and above.

UDTFs can accept entire tables as input arguments, enabling complex stateful transformations and aggregations.

### `eval()` and `terminate()` lifecycle methods

Table arguments in UDTFs make use of the following functions to process each row:

- `eval()`: Called once for each row in the input table. This is the main processing method and is required.
- `terminate()`: Called once at the end of each partition, after all rows have been processed by `eval()`. Use this method to yield final aggregated results or perform cleanup operations. This method is optional but essential for stateful operations like aggregations, counting, or batch processing.

For more information about `eval()` and `terminate()` methods, see [Apache Spark documentation: Python UDTF](https://spark.apache.org/docs/latest/api/python/tutorial/sql/python_udtf.html).

### Row access patterns

`eval()` receives rows from TABLE arguments as [pyspark.sql.Row](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/row) objects. You can access values by column name (`row['id']`, `row['name']`) or by index (`row[0]`, `row[1]`).

- **Schema flexibility**: Declare TABLE arguments without schema definitions (for example, `data TABLE`, `t TABLE`). The function accepts any table structure, so your code should validate that required columns exist.

See [Example: Match IP addresses against CIDR network blocks](#ip-cidr-example) and [Example: Batch image captioning using Azure Databricks vision endpoints](#image-captioning-example).
