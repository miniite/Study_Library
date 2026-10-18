---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure app authorization and user authorization for agents deployed on Databricks Apps, including service principals and OBO scopes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agents often need to authenticate to other resources to complete tasks. For example, a deployed agent might need to access an AI Search index to query unstructured data, a serving endpoint to call a foundation model, or Unity Catalog functions to execute custom logic.

This page covers authentication methods for agents deployed on Databricks Apps. For agents deployed on Model Serving endpoints, see [Authentication for agents (Model Serving)](<../agent_authentication_model_serving/_index.md>).

Databricks Apps provides two authentication methods for agents. Each method serves different use cases:

| Method | Description | When to use |
| --- | --- | --- |
| **[App authorization](#app-authorization)** | Agent authenticates using an automatically created service principal with consistent permissions. Previously called Service Principal authentication. | Most common use case. Use when all users should have the same access to resources. |
| **[User authorization](#user-authorization)** | Agent authenticates using the identity of the user making the request. Previously called On-Behalf-Of (OBO) authentication. | Use when you need user-specific permissions, audit trails, or fine-grained access control with Unity Catalog. |

You can combine both methods in a single agent. For example, use app authorization to access a shared AI Search index while using user authorization to query user-specific tables.

## Sections (read in order)

1. [Configure authentication with the workspace UI or Declarative Automation Bundles](<01_Configure_authentication_with_the.md>)
2. [App authorization](<02_App_authorization.md>)
3. [User authorization](<03_User_authorization.md>)
4. [Authenticate to legacy workspace MCP endpoints](<04_Authenticate_to_legacy_workspace_M.md>)
5. [Authenticate to MCP Services](<05_Authenticate_to_MCP_Services.md>)
