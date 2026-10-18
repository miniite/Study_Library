---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf_0f2953/04_Python_base_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined functions in Databricks Connect for Python - Python base environment

[← Automatic management of UDF dependencies](<03_Automatic_management_of_UDF_depend.md>) · [overview ↑](<_index.md>) · section 4/4 of [User-defined functions in Databricks Connect for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about how to use user-defined functions (UDFs) with Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

UDFs are executed on the Databricks compute and not on the client. The base Python environment in which UDFs are executed depends on the Databricks compute.

For clusters, the base Python environment is the Python environment of the Databricks Runtime version running on the cluster. The Python version and the list of packages in this base environment are found under the *System environment* and *Installed Python libraries* sections of the [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

For serverless compute, the base Python environment corresponds to the [serverless environment version](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/#environment-version) according to the following table. Databricks Connect versions not listed in this table either do not support serverless yet or have reached end-of-support. See [version support matrix](<../requirements.md#versions>) and [end-of-support Databricks Connect versions](<../requirements.md#end-of-support-versions>).

| Databricks Connect version | UDF serverless environment |
| --- | --- |
| 18.0, Python 3.12 | [Version 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five) |
| 17.2 to 17.3, Python 3.12 | [Version 4](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/four) |
| 16.4.1 to below 17, Python 3.12 | [Version 3](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/three) |
| 15.4.10 to below 16, Python 3.12 | [Version 3](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/three) |
| 15.4.10 to below 16, Python 3.11 | [Version 2](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/two) |
