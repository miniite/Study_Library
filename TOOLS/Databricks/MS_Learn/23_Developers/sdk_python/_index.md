---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Python

**Learn page, split into 8 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Databricks SDK for Python to automate Databricks operations using Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks recommends Declarative Automation Bundles for creating, developing, deploying, and testing jobs and other Databricks resources as source code. See [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

In this article, you learn how to automate Azure Databricks operations and accelerate development with the [Databricks SDK for Python](https://pypi.org/project/databricks-sdk/). This article supplements the Databricks SDK for Python [documentation](https://databricks-sdk-py.readthedocs.io) on Read The Docs and the [code examples](https://github.com/databricks/databricks-sdk-py/tree/main/examples) in the Databricks SDK for Python repository in GitHub.

Note

The Databricks SDK for Python is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and is okay to use in production.

During the Beta period, Databricks recommends that you pin a dependency on the specific minor version of the Databricks SDK for Python that your code depends on. For example, you can pin dependencies in files such as `requirements.txt` for `venv`, or `pyproject.toml` and `poetry.lock` for Poetry. For more information about pinning dependencies, see [Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html) for `venv`, or [Installing dependencies](https://python-poetry.org/docs/basic-usage/#installing-dependencies) for Poetry.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Get started with the Databricks SDK for Python](<02_Get_started_with_the_Databricks_SD.md>)
3. [Authenticate the Databricks SDK for Python with your Azure Databricks account or workspace](<03_Authenticate_the_Databricks_SDK_fo.md>)
4. [Use the Databricks SDK for Python from an Azure Databricks notebook](<04_Use_the_Databricks_SDK_for_Python.md>)
5. [Use Databricks Utilities](<05_Use_Databricks_Utilities.md>)
6. [Code examples](<06_Code_examples.md>)
7. [Testing](<07_Testing.md>)
8. [Troubleshooting](<08_Troubleshooting.md>)
