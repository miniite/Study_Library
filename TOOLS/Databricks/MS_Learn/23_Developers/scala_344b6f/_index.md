---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_344b6f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Session-scoped Scala and Java UDFs

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/udf/scala)

<!-- explainer:start -->
> **From Microsoft Learn** - Create session-scoped Scala and Java UDFs in Azure Databricks, including inline Scala UDFs, Java UDFs from JARs, and null-handling best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala](https://learn.microsoft.com/en-us/azure/databricks/udf/scala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Scala and Java UDFs can be registered in Unity Catalog for governance, reuse, and discoverability. See [Scala and Java user-defined functions (UDFs) in Unity Catalog](<../scala_java_uc/_index.md>).

This page describes how to create session-scoped Scala and Java UDFs in Azure Databricks. Session-scoped UDFs are defined in a notebook or job and apply only to the current SparkSession. For the SQL language reference, see [External user-defined scalar functions (UDFs)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-udf-scalar).

## Sections (read in order)

1. [Choose your approach](<01_Choose_your_approach.md>)
2. [Requirements](<02_Requirements.md>)
3. [Access a Unity Catalog secret from a session-scoped Scala UDF](<03_Access_a_Unity_Catalog_secret_from.md>)
4. [Files with UDF](<04_Files_with_UDF.md>)
5. [Register a Java UDF from a JAR](<05_Register_a_Java_UDF_from_a_JAR.md>)
6. [Evaluation order and null checking](<06_Evaluation_order_and_null_checking.md>)
