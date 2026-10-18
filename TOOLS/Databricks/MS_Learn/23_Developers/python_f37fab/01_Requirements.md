---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_f37fab/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration in Python - Requirements

[← overview](<_index.md>) · [Create a project from the template →](<02_Create_a_project_from_the_template.md>) · section 1/8 of [Bundle configuration in Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to work with Python support for Declarative Automation Bundles
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/python/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Python support for Declarative Automation Bundles, you must first:

1. Install the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/), version 0.275.0 or above. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
2. Authenticate to your Databricks workspace if you have not done so already:

   ```bash
   databricks configure
   ```
3. Install [uv](https://docs.astral.sh/uv). See [Installing uv](https://docs.astral.sh/uv/getting-started/installation/). Python for Declarative Automation Bundles uses uv to create a virtual environment and install the required dependencies. Alternatively, you can configure your Python environment using other tools such as [venv](https://docs.python.org/3/library/venv.html).
