---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pipelines_tutorial/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipelines with Declarative Automation Bundles - Requirements

[← overview](<_index.md>) · [Step 1: Set up authentication →](<02_Step_1_Set_up_authentication.md>) · section 1/5 of [Develop pipelines with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Databricks CLI version 0.283.0 or above. To check your installed version of the Databricks CLI, run the command `databricks -v`. To install the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- [uv](https://docs.astral.sh/uv/getting-started/installation/) is required to run tests and to install dependencies for this project from an IDE.
- The remote workspace must have workspace files enabled. See [What are workspace files?](<../../06_Data_guides/workspace.md>).
- An existing catalog for tables in the pipeline. See [Create catalogs](<../../06_Data_guides/create_catalog/_index.md>).

### (Optional) Install a Python module to support local pipeline development

Databricks provides a Python module to assist your local development of Lakeflow pipelines code by providing syntax checking, autocomplete, and data type checking as you write code in your IDE.

The Python module for local development is available on PyPi. To install the module, see [Python stub for DLT](https://pypi.org/project/databricks-dlt/).
