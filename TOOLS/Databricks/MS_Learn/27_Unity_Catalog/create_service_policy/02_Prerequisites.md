---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy - Prerequisites

[← Choose a policy type](<01_Choose_a_policy_type.md>) · [Attach a built-in policy →](<03_Attach_a_built_in_policy.md>) · section 2/8 of [Create and attach a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- An account administrator must enable the beta for your account from the **Previews** page in the account console.
- To attach any policy to a service: `MANAGE` on the target service securable.
- For a built-in guardrail or a custom LLM-as-a-judge policy with an evaluator other than the default: `EXECUTE` on the evaluator model service you choose, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. See [Grant access to a model service](<../../12_Unity_Gateway/model_services/03_Grant_access_to_a_model_service.md#grant-access-to-a-model-service>).
- For a custom SQL policy: `CREATE FUNCTION` privilege on the target schema to create the policy function, and `EXECUTE` on the policy function to attach it.
- For an external service policy: `USE CONNECTION` on the Unity Catalog HTTP connection. See [Before you begin](<../external_policies/02_Before_you_begin.md#before-you-begin>).

Note

If a label differs from these steps, follow the in-product labels. A policy applies to all account users on the service, so leave **Applied to** set to **All account users**.
