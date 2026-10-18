---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/09_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - Limitations

[← Fail-closed behavior](<08_Fail_closed_behavior.md>) · [overview ↑](<_index.md>) · section 9/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply:

- **Transformation**: Service policies return a decision (ALLOW, DENY, or ASK) and don't transform request or response content. The one exception is the built-in [`system.ai.detect_sensitive_data`](<../detect_sensitive_data/_index.md>) policy, which can redact matched values on model services.
- **External service policies**: An external service policy returns `ALLOW` or `DENY` only, and supports OAuth machine-to-machine authentication only. See [External service policy limitations](<../external_policies/07_Fail_closed_behavior.md#limitations>).
- **Supported services**: Service policies apply to MCP Services, Model Services, and Model Provider Services. Agent Services are not supported.
- **Model provider service passthrough**: On a model provider service, Azure Databricks does not evaluate service policies on [passthrough requests](<../../12_Unity_Gateway/query_model_provider_services.md#query-an-unmanaged-path-passthrough>), which Unity Gateway forwards to the provider unchanged when you enable **Forward all URL paths**. Policies apply only to the provider's [supported API paths](<../../12_Unity_Gateway/query_model_provider_services.md#query-supported-apis>).
- **Conversation window**: Only input evaluation on model and model provider services can use a conversation window. Output evaluation and MCP services judge a single message or tool call. See [How built-in service policies work](#how-service-policies-work).
- **Nested evaluation**: If the evaluator model service you select for a built-in service policy has its own policies attached, Azure Databricks skips them when running the evaluation. This prevents recursion.

## Next steps

- [Create and attach a service policy](<../create_service_policy/_index.md>)
- [Service policy examples](<../policy_examples/_index.md>)
- [Detect sensitive data with a service policy](<../detect_sensitive_data/_index.md>)
- [Enforce a partner guardrail with an external service policy](<../external_policies/_index.md>)
- [Service policy function reference](<../policy_function_reference.md>)
- [Tutorial: Add service policy guardrails to a model service](<../../12_Unity_Gateway/moderate_tutorial/_index.md>)
