---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the serverless environment

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage the environment, dependencies, memory size, and serverless usage policy in your serverless notebooks and job tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to configure the serverless environment for notebooks and job tasks. For standard serverless notebooks, use the **Environment** side pane to select a base environment, install notebook-scoped dependencies, configure memory, and apply usage policies. For job tasks, configure the environment when you create or edit a task.

In the Shared Serverless for Git Folders experience, notebooks and files attached to the same compute resource use an environment managed by a `pyproject.toml` file at the root of the Git folder instead of a notebook-scoped dependency list. See [Manage the Shared Serverless for Git Folders environment](<../git_folder_serverless.md#project-environment>).

To expand the **Environment** side pane, click the ![environment](<../../_media/serverless_environment_icon_aaba6b_b87a17.png>) button to the right of the notebook.

![Serverless environment pane](<../../_media/serverless_notebook_environment_e78271_311502.png>)

## Sections (read in order)

1. [Select a base environment](<01_Select_a_base_environment.md>)
2. [Add dependencies to the notebook](<02_Add_dependencies_to_the_notebook.md>)
3. [Use AI Runtime (serverless GPU)](<03_Use_AI_Runtime_serverless_GPU.md>)
4. [Use high memory serverless compute](<04_Use_high_memory_serverless_compute.md>)
5. [Select a serverless usage policy](<05_Select_a_serverless_usage_policy.md>)
6. [Reset the environment dependencies](<06_Reset_the_environment_dependencies.md>)
7. [Configure environment for job tasks](<07_Configure_environment_for_job_task.md>)
