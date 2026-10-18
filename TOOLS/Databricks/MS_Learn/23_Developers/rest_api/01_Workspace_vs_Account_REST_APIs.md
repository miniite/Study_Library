---
id: "TOOLS/Databricks/MS_Learn/23_Developers/rest_api/01_Workspace_vs_Account_REST_APIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks REST API - Workspace vs Account REST APIs

[← overview](<_index.md>) · [Call a REST API →](<02_Call_a_REST_API.md>) · section 1/3 of [Azure Databricks REST API](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about the Databricks REST API, how to call it, and performance best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/rest-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides two sets of REST APIs. Workspace APIs manage resources inside a single workspace, such as clusters, jobs, notebooks, and Unity Catalog objects, and you call them using your [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>) as the host. Account APIs manage account-wide resources, such as user and group provisioning, workspace creation, network and billing configuration, and account-level Unity Catalog settings, and you call them using your [account console login URL and account ID](<../../25_Administration/account_settings.md#account-id>).

For the operations available in each set, see the [workspace API reference](https://docs.databricks.com/api/workspace/introduction) and the [account API reference](https://docs.databricks.com/api/account/introduction).
