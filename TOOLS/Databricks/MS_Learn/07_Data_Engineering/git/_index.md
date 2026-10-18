---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/git"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/git"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Git with Lakeflow Jobs

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/git)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure Git-backed Lakeflow Jobs tasks: check out source from a remote repository, use sparse checkout for large repos, and optimize checkout caching.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/git](https://learn.microsoft.com/en-us/azure/databricks/jobs/git); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Job tasks can check out source code directly from a remote Git repository.

The following task types support remote Git repositories:

- Notebooks
- Python scripts
- SQL files
- data build tool (dbt) projects

All tasks in a job must reference the same commit in the remote repository. When a job run begins, Azure Databricks takes a snapshot of the specified branch or commit, so that all tasks in that run use the same version of the code.

When you view the run history of a task that runs code stored in a remote Git repository, the **Task run details** pane includes Git details, including the commit SHA associated with the run. See [View task run history](<../monitor/_index.md>).

Note

Tasks configured to use a remote Git repository cannot write to workspace files. These tasks must write temporary data to ephemeral storage attached to the driver node and persistent data to a volume or table.

## Sections (read in order)

1. [Git repository source vs. Git folders + Configure a Git provider for a job](<01_Git_repository_source_vs_Git_folde.md>)
2. [Sparse checkout for large repositories](<02_Sparse_checkout_for_large_reposito.md>)
