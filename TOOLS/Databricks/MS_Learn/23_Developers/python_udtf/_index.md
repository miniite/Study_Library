---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_udtf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs)

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to implement Python user-defined table functions on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) in Databricks Runtime 14.3 LTS and above.

A user-defined table function (UDTF) allows you to register functions that return tables instead of scalar values. Unlike scalar functions that return a single result value from each call, each UDTF is invoked in a SQL statement's `FROM` clause and returns an entire table as output.

Each UDTF call can accept zero or more arguments. These arguments can be scalar expressions or table arguments representing entire input tables.

UDTFs can be registered in two ways:

- Unity Catalog: Register the UDTF as a governed object in Unity Catalog. See [Python user-defined table functions (UDTFs) in Unity Catalog](<../udtf_unity_catalog/_index.md>).
- Session-scoped: Register to the local `SparkSession`, isolated to the current notebook or job.

Tip

Databricks recommends registering UDTFs in Unity Catalog to take advantage of centralized governance that makes it easier to securely share and reuse functions across users and teams.

## Sections (read in order)

1. [Basic UDTF syntax](<01_Basic_UDTF_syntax.md>)
2. [Upgrade a session-scoped UDTF to Unity Catalog](<02_Upgrade_a_session_scoped_UDTF_to_U.md>)
3. [Compute a dynamic schema at function call time](<03_Compute_a_dynamic_schema_at_functi.md>)
4. [Yield output rows](<04_Yield_output_rows.md>)
5. [Pass table arguments to a UDTF](<05_Pass_table_arguments_to_a_UDTF.md>)
