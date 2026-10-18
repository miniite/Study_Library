---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf_0f2953"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined functions in Databricks Connect for Python

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about how to use user-defined functions (UDFs) with Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 and above.

Databricks Connect for Python supports [user-defined functions (UDF)](<../udf/_index.md>). When a DataFrame operation that includes UDFs is executed, the UDFs are serialized by Databricks Connect and sent to the server as part of the request.

For information about UDFs for Databricks Connect for Scala, see [User-defined functions in Databricks Connect for Scala](<../udf_4c967b.md>).

Note

Because the user-defined function is serialized and deserialized, the Python version of the client must match the Python version on the Azure Databricks compute. For supported versions, see the [version support matrix](<../requirements.md#versions>).

## Sections (read in order)

1. [Define a UDF](<01_Define_a_UDF.md>)
2. [Manage UDF dependencies](<02_Manage_UDF_dependencies.md>)
3. [Automatic management of UDF dependencies](<03_Automatic_management_of_UDF_depend.md>)
4. [Python base environment](<04_Python_base_environment.md>)
