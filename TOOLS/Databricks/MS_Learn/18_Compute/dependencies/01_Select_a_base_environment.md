---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dependencies/01_Select_a_base_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the serverless environment - Select a base environment

[← overview](<_index.md>) · [Add dependencies to the notebook →](<02_Add_dependencies_to_the_notebook.md>) · section 1/7 of [Configure the serverless environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to manage the environment, dependencies, memory size, and serverless usage policy in your serverless notebooks and job tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A base environment determines the pre-installed libraries and environment version available for your serverless notebook. The **Base environment** selector in the **Environment** side pane is where you choose your environment. To see details on each environment version, see [Serverless environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/#environment-version). Databricks recommends using the latest version to get the most up-to-date notebook features.

The **Base environment** selector includes the following options:

- **Standard**: The default serverless base environment with Databricks-provided libraries.
- **ML**: A base environment with the Python and system packages from Databricks Runtime for Machine Learning pre-installed. Use this environment to migrate classic Databricks Runtime for Machine Learning workloads to serverless compute. See  [ML base environment](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five#ml-environment).
- **AI**: An AI-optimized base environment with pre-installed machine learning (ML) libraries. This option appears only when an accelerator (GPU) is selected. See [AI environment](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five-gpu#ai-environment).
- **More**: Expands to show additional options:
  - Previous versions of Standard, ML, and AI environments.
  - **Custom**: Specify a custom environment using a YAML file.
- **Workspace environments**: Lists all compatible base environments configured for your workspace by an administrator.

To select a base environment:

1. In the notebook UI, click the **Environment** side pane ![environment](<../../_media/serverless_environment_icon_aaba6b_b87a17.png>).
2. Under **Base environment**, select an environment from the drop-down menu.
3. Click **Apply**.
