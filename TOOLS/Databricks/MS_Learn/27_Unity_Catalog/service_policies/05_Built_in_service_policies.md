---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/05_Built_in_service_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - Built-in service policies

[← Order of evaluation](<04_Order_of_evaluation.md>) · [How built-in service policies work →](<06_How_built_in_service_policies_work.md>) · section 5/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides built-in service policies under the `system.ai` namespace. These cover common governance scenarios without custom SQL. The Azure Databricks **AI guardrails** are built-in service policies: preconfigured, Azure Databricks-managed policies (such as unsafe-content and jailbreak detection) that you attach the same way as a custom policy:

- `system.ai.block_unsafe_content`: denies interactions that contain unsafe or harmful content.
- `system.ai.block_jailbreak`: denies requests that attempt to circumvent model safety instructions.
- `system.ai.block_hallucination`: denies responses that contain hallucinated content.
- `system.ai.detect_sensitive_data`: detects structured sensitive data (such as credit card numbers and Social Security numbers) and either blocks the interaction or redacts the matched values. Unlike the others, it's deterministic (pattern-based, no evaluator model) and can redact rather than only block. See [Detect sensitive data with a service policy](<../detect_sensitive_data/_index.md>).

To use a built-in policy, attach it to a service. You need `MANAGE` on the target service.

Note

The built-in policies are Azure Databricks-managed and don't appear as functions you can browse in the `system.ai` schema in Catalog Explorer. You select and attach them by name through the Unity Gateway UI, as described in [Create and attach a service policy](<../create_service_policy/_index.md>).
