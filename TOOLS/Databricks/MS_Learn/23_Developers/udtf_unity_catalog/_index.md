---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udtf_unity_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) in Unity Catalog

**Learn page, split into 11 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to register Python user-defined table functions (UDTFs) in Unity Catalog on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Unity Catalog user-defined table function (UDTF) registers functions that return complete tables instead of scalar values. Unlike scalar functions that return a single result value from each call, UDTFs are invoked in a SQL statement's `FROM` clause and can return multiple rows and columns.

UDTFs are particularly useful for:

- Transforming arrays or complex data structures into multiple rows
- Integrating external APIs or services into SQL workflows
- Implementing custom data generation or enrichment logic
- Processing data that requires stateful operations across rows

Each UDTF call accepts zero or more arguments. These arguments can be scalar expressions or table arguments representing entire input tables.

UDTFs can be registered in two ways:

- Unity Catalog: Register the UDTF as a governed object in Unity Catalog.
- Session-scoped: Register to the local `SparkSession`, isolated to the current notebook or job. See [Python user-defined table functions (UDTFs)](<../python_udtf/_index.md>).

## Sections (read in order)

1. [Requirements + Create a UDTF in Unity Catalog](<01_Requirements_Create_a_UDTF_in_Unit.md>)
2. [Table arguments](<02_Table_arguments.md>)
3. [Compute a dynamic output schema (polymorphic UDTFs)](<03_Compute_a_dynamic_output_schema_po.md>)
4. [Environment isolation](<04_Environment_isolation.md>)
5. [Practical examples - Example: Re-implementing `explode`](<05_Practical_examples_Example_Re_impl.md>)
6. [Practical examples - Example: IP address geolocation via REST API](<06_Practical_examples_Example_IP_addr.md>)
7. [Practical examples - Example: Match IP addresses against CIDR network blocks](<07_Practical_examples_Example_Match_I.md>)
8. [Practical examples - Example: Batch image captioning using Azure Databricks vision endpoints](<08_Practical_examples_Example_Batch_i.md>)
9. [Practical examples - Example: ROC curve and AUC computation for ML model evaluation](<09_Practical_examples_Example_ROC_cur.md>)
10. [Practical examples - Example: Dynamic column projection from a table argument](<10_Practical_examples_Example_Dynamic.md>)
11. [Limitations](<11_Limitations.md>)
