---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

For an overview of service policies, see [Service policies for AI securables](<../service_policies/_index.md>).

You create a service policy and attach it to an [MCP Service](<../../12_Unity_Gateway/govern_mcp_service/_index.md>), [Model Service](<../../12_Unity_Gateway/model_services/_index.md>), or [Model Provider Service](<../../12_Unity_Gateway/model_provider_services.md>) through the **Unity Gateway** UI. The policy governs each interaction at two evaluation points:

- The input phase (ON CALL) before Azure Databricks invokes the service.
- The output phase (ON RESULT) after the service responds.

## Sections (read in order)

1. [Choose a policy type](<01_Choose_a_policy_type.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Attach a built-in policy](<03_Attach_a_built_in_policy.md>)
4. [Create an LLM-as-a-judge policy](<04_Create_an_LLM_as_a_judge_policy.md>)
5. [Create a SQL policy](<05_Create_a_SQL_policy.md>)
6. [Attach an external service policy](<06_Attach_an_external_service_policy.md>)
7. [Verify the policy](<07_Verify_the_policy.md>)
8. [Debug and audit a policy decision](<08_Debug_and_audit_a_policy_decision.md>)
