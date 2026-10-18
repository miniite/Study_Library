---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_notebook_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create clusters, notebooks, and jobs with Terraform

**Learn page, split into 3 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Databricks Terraform provider to create a cluster, a notebook, and a job in an existing Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to use the [Databricks Terraform provider](<../terraform/_index.md>) to create a [cluster](<../../18_Compute/compute.md>), a [notebook](<../../20_Notebooks/notebooks.md>), and a [job](<../../07_Data_Engineering/configure_job/_index.md>) in an existing Azure Databricks [workspace](<../../05_Workspace_UI/workspace.md>).

You can also adapt the Terraform configurations in this article to create custom clusters, notebooks, and jobs in your workspaces.

## Sections (read in order)

1. [Step 1: Create and configure the Terraform project](<01_Step_1_Create_and_configure_the_Te.md>)
2. [Step 2: Run the configurations](<02_Step_2_Run_the_configurations.md>)
3. [Step 3: Explore the results](<03_Step_3_Explore_the_results.md>)
