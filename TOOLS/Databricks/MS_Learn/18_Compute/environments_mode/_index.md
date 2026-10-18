---
id: "TOOLS/Databricks/MS_Learn/18_Compute/environments_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies using environments

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use environments to manage dependencies at the workload level on classic compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode](https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page using the **Environments for Standard Compute** toggle. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

On a classic compute resource that uses the **Environments** dependency mode, you manage dependencies at the workload level using [base environments](<../dependencies/_index.md>) instead of installing compute-scoped libraries.

Environment settings stay isolated from compute-level changes, so workloads don't break when the compute changes underneath them. And because Azure Databricks caches base environments, dependencies don't resolve and install at startup, so compute starts faster and avoids failures from package resolution, repository availability, or network reliability.

In a notebook attached to a classic compute resource that uses the **Environments** dependency mode, select a base environment and add dependencies from the notebook's **Environment** side pane. For job tasks, configure dependencies with a job environment specification.

## Sections (read in order)

1. [Requirements + Set the dependency mode](<01_Requirements_Set_the_dependency_mo.md>)
2. [Select a base environment](<02_Select_a_base_environment.md>)
3. [Use environments in a job](<03_Use_environments_in_a_job.md>)
