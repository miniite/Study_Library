---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_python/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Python - Requirements

[← overview](<_index.md>) · [Get started with the Databricks SDK for Python →](<02_Get_started_with_the_Databricks_SD.md>) · section 1/8 of [Databricks SDK for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to use the Databricks SDK for Python to automate Databricks operations using Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the Databricks SDK for Python from within an Azure Databricks notebook or from your local development machine.

- To use the Databricks SDK for Python from within an Azure Databricks notebook, skip ahead to [Use the Databricks SDK for Python from an Azure Databricks notebook](#notebook).
- To use the Databricks SDK for Python from your local development machine, complete the steps in this section.

To use the Databricks SDK for Python, your development machine must have:

- Azure Databricks [authentication](#authentication) configured.
- [Python](https://www.python.org/) 3.8 or higher installed. For automating Azure Databricks compute resources, Databricks recommends that you have the major and minor versions of Python installed that match the one that is installed on your target Azure Databricks compute resource. This article's examples rely on automating clusters with Databricks Runtime 13.3 LTS, which has Python 3.10 installed. For the correct version, see [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for your cluster's Databricks Runtime version.
- Databricks recommends that you create and activate a Python *virtual environment* for each Python project that you use with the Databricks SDK for Python. Python virtual environments help to make sure that your code project is using compatible versions of Python and Python packages (in this case, the Databricks SDK for Python package). For more information on Python virtual environments, see [venv](https://docs.python.org/3/library/venv.html) or [Poetry](https://python-poetry.org/docs/basic-usage/#using-your-virtual-environment).
