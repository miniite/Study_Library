---
id: "TOOLS/Databricks/MS_Learn/25_Administration/base_environment/02_Use_workspace_base_environments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace base environments - Use workspace base environments

[← Permissions](<01_Permissions.md>) · [Create and export an environment specification →](<03_Create_and_export_an_environment_s.md>) · section 2/5 of [Manage workspace base environments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Configure and manage workspace base environments for serverless compute and for classic compute that manages dependencies with environments in your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Users can select a workspace base environment from the **Base environment** drop-down menu in the **Environment** side pane. Workspace base environments appear in the drop-down menu alongside other options like **Standard**, **ML**, **AI**, and **Custom**.

When a workspace base environment is selected, the pre-built cached environment loads quickly, reducing startup time for notebooks and jobs. For jobs, using workspace base environments improves performance because the dependencies are already cached.

For instructions on configuring base environments in notebooks, see  [Select a base environment](<../../18_Compute/dependencies/_index.md>). For instructions on using managed base environments in jobs, see [Configure environment for job tasks](<../../18_Compute/dependencies/_index.md>). For instructions on selecting a base environment on classic compute that manages dependencies with environments, see [Use environments in a notebook](<../../18_Compute/environments_mode/_index.md>).
