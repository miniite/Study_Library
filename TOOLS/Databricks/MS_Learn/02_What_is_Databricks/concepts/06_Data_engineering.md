---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/concepts/06_Data_engineering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks components - Data engineering

[← Computation management](<05_Computation_management.md>) · [AI and machine learning →](<07_AI_and_machine_learning.md>) · section 6/8 of [Azure Databricks components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn fundamental Azure Databricks components such as workspaces, data objects, clusters, machine learning models, and access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data engineering tools aid collaboration among data scientists, data engineers, data analysts, and machine learning engineers.

### Workspace

A [workspace](<../../05_Workspace_UI/workspace.md>) is an environment for accessing all of your Azure Databricks assets. A workspace organizes objects (notebooks, libraries, dashboards, and experiments) into [folders](<../../05_Workspace_UI/workspace_browser.md#folders>) and provides access to data objects and computational resources.

### Notebook

A web-based interface for creating data science and machine learning workflows that can contain runnable commands, visualizations, and narrative text. See [Databricks notebooks](<../../20_Notebooks/notebooks.md>).

### Library

A package of code available to the notebook or job running on your cluster. Databricks runtimes include many libraries, and you can also upload your own. See [Install libraries](<../../18_Compute/libraries/_index.md>).

### Git folder (formerly Repos)

A folder whose contents are co-versioned together by syncing them to a remote Git repository. [Databricks Git folders](<../../23_Developers/repos.md>) integrate with Git to provide source and version control for your projects.
