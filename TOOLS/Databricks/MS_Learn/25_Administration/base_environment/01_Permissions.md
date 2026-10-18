---
id: "TOOLS/Databricks/MS_Learn/25_Administration/base_environment/01_Permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace base environments - Permissions

[← overview](<_index.md>) · [Use workspace base environments →](<02_Use_workspace_base_environments.md>) · section 1/5 of [Manage workspace base environments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Configure and manage workspace base environments for serverless compute and for classic compute that manages dependencies with environments in your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Only workspace admins can create and manage a workspace's base environments.
- All workspace users have access to a workspace's base environments.
- All workspace users can create custom serverless environment specifications.

## How workspace base environments work in Azure Databricks

In Azure Databricks, a base environment is a shareable YAML specification that defines a [serverless environment version](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/) and a set of additional Python dependencies. Workspace admins create and manage base environments so users can quickly start from a consistent, cached environment and optionally add their own libraries. Users select these base environments from serverless notebooks and from classic compute that [manages dependencies with environments](<../../18_Compute/environments_mode/_index.md>).

## Databricks-provided base environments

Databricks provides pre-built base environments that can be set as the workspace default:

- **ML**: A base environment with the Python and system packages from Databricks Runtime for Machine Learning pre-installed. Use this environment to migrate classic Databricks Runtime for Machine Learning workloads to serverless compute. See  [ML base environment](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five#ml-environment).

- **AI**: An AI-optimized base environment with pre-installed machine learning (ML) libraries. This option appears only when an accelerator (GPU) is selected. See [AI environment](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five-gpu#ai-environment).
