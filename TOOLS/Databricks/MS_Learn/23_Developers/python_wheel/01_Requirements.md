---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_wheel/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build a Python wheel file using Declarative Automation Bundles - Requirements

[← overview](<_index.md>) · [Create the bundle using a template →](<02_Create_the_bundle_using_a_template.md>) · section 1/3 of [Build a Python wheel file using Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to build and deploy Python wheel files in Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python-wheel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Databricks CLI version 0.218.0 or above is installed, and authentication is configured. To check your installed version of the Databricks CLI, run the command `databricks -v`. To install the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install). To configure authentication, see [Configure access to your workspace](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/tutorial#auth).
- [uv](https://docs.astral.sh/uv/getting-started/installation/) is required to run tests and to install dependencies for this project from an IDE.
- The remote workspace must have workspace files enabled. See [What are workspace files?](<../../06_Data_guides/workspace.md>).
- An existing catalog. To create a catalog, see [Create catalogs](<../../06_Data_guides/create_catalog/_index.md>).
