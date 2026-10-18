---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_e51cb7"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python scalar user-defined functions (UDFs)

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/udf/python)

<!-- explainer:start -->
> **From Microsoft Learn** - Register and invoke Python scalar UDFs in Azure Databricks, including service credentials, secrets, named handlers, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python](https://learn.microsoft.com/en-us/azure/databricks/udf/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Python scalar UDFs let you run custom Python logic inside SQL queries on Azure Databricks. This page shows how to register and invoke them, use service credentials and secrets, and handle subexpression evaluation-order caveats in Spark SQL.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Variants with UDF](<02_Variants_with_UDF.md>)
3. [Files with UDF](<03_Files_with_UDF.md>)
4. [Evaluation order and null checking](<04_Evaluation_order_and_null_checking.md>)
5. [Service credentials in Python UDFs](<05_Service_credentials_in_Python_UDFs.md>)
6. [Limitations](<06_Limitations.md>)
