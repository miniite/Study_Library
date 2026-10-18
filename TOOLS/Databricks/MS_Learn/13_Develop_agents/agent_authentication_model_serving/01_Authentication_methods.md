---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication_model_serving/01_Authentication_methods"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents (Model Serving) - Authentication methods

[← overview](<_index.md>) · [Authenticate to legacy workspace MCP endpoints →](<02_Authenticate_to_legacy_workspace_M.md>) · section 1/5 of [Authentication for agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about authentication methods for agents accessing Databricks and external resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table compares the available authentication methods. You can mix and match any of these approaches:

| Method | Description | Security posture | Setup complexity |
| --- | --- | --- | --- |
| **[Automatic authentication passthrough](#automatic-authentication-passthrough)** | Agent runs with the permissions of the user who deployed it Databricks automatically manages short-lived credentials for declared resources | Short-lived credentials, automatic rotation | Low - declare dependencies at logging time |
| **[On-behalf-of-user authentication (OBO)](#on-behalf-of-user-authentication)** | The agent runs with the permissions of the end user making the request. | Uses end user's credentials with restricted scopes | Medium - requires scope declaration and runtime initialization |
| **[Manual authentication](#manual-authentication)** | Explicitly provide credentials using environment variables | Long-lived credentials need rotation management | High - requires manual credential management |

### Choose the right authentication method for your resource

Use this flowchart to choose the right authentication method for each resource. You can combine methods as needed, and an agent can use a different method for each resource depending on its use case.

1. **Is per-user access control or user-attributed auditing required?**

   - Yes → Use [On-behalf-of-user authentication](#on-behalf-of-user-authentication)
   - No → Continue to step 2
2. **Do all resources [support automatic authentication](#supported-resources-for-automatic-passthrough)?**

   - Yes → Use [Automatic authentication passthrough](#automatic-authentication-passthrough) (recommended)
   - No → Use [Manual authentication](#manual-authentication)
