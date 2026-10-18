---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog

**Learn page, split into 10 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

User-defined functions (UDFs) in Unity Catalog extend SQL and Python capabilities within Azure Databricks. They let you define, use, and securely share and govern custom functions across computing environments.

Python UDFs registered as functions in Unity Catalog differ in scope and support from PySpark UDFs scoped to a notebook or SparkSession. See [Python scalar user-defined functions (UDFs)](<../python_e51cb7/_index.md>).

To register UDFs written in Scala or Java in Unity Catalog, see [Scala and Java user-defined functions (UDFs) in Unity Catalog](<../scala_java_uc/_index.md>).

To see which workloads and tables reference a UDF in Unity Catalog before you modify it, see [View UDF lineage](<../../27_Unity_Catalog/data_lineage/02_View_lineage_in_Catalog_Explorer.md#view-udf-lineage>).

See [CREATE FUNCTION (SQL, Python, Scala, and Java)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function) for complete SQL language reference.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Creating SQL and Python UDFs in Unity Catalog](<02_Creating_SQL_and_Python_UDFs_in_Un.md>)
3. [Use a named handler in a scalar Python UDF](<03_Use_a_named_handler_in_a_scalar_Py.md>)
4. [Use secrets in a Python UDF](<04_Use_secrets_in_a_Python_UDF.md>)
5. [Extend UDFs using custom dependencies](<05_Extend_UDFs_using_custom_dependenc.md>)
6. [Share UDFs in Unity Catalog](<06_Share_UDFs_in_Unity_Catalog.md>)
7. [Environment isolation](<07_Environment_isolation.md>)
8. [UDFs for security and compliance](<08_UDFs_for_security_and_compliance.md>)
9. [Best practices](<09_Best_practices.md>)
10. [Timestamp timezone behavior for row-at-a-time inputs](<10_Timestamp_timezone_behavior_for_ro.md>)
