---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to create Scala and Java user-defined functions (UDFs), register them in Unity Catalog, and share them across compute environments. Unity Catalog UDFs let you reuse existing JVM logic with Unity Catalog governance and access controls.

Unlike [session-scoped Scala UDFs](<../scala_344b6f/_index.md>) that are limited to a single notebook or cluster, registered UDFs in Unity Catalog are:

- **Governed**: Managed with Unity Catalog permissions and access controls.
- **Reusable**: Shared across teams, notebooks, jobs, and pro and serverless SQL warehouses.
- **Discoverable**: Visible in Catalog Explorer and system tables.
- **Isolated**: Run in sandboxes with a one-time cold-start cost per session. Subsequent calls are fast.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Build locally](<02_Build_locally.md>)
3. [Build in a notebook](<03_Build_in_a_notebook.md>)
4. [Register your UDF in Unity Catalog](<04_Register_your_UDF_in_Unity_Catalog.md>)
5. [Access a Unity Catalog secret from a Scala UDF](<05_Access_a_Unity_Catalog_secret_from.md>)
6. [Governance and sharing](<06_Governance_and_sharing.md>)
7. [Performance optimization](<07_Performance_optimization.md>)
8. [Best practices](<08_Best_practices.md>)
