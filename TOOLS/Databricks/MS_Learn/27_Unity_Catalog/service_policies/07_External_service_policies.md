---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/07_External_service_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - External service policies

[← How built-in service policies work](<06_How_built_in_service_policies_work.md>) · [Fail-closed behavior →](<08_Fail_closed_behavior.md>) · section 7/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An external service policy enforces the decisions of a third-party guardrail vendor, such as an AI security or data-loss-prevention service. You attach it with the **External** guardrail type and point it at a Unity Catalog HTTP connection that stores the vendor's endpoint and OAuth machine-to-machine credentials. On each evaluation, Azure Databricks sends the content under evaluation to the vendor, which returns `ALLOW` or `DENY` with an optional reason, and Azure Databricks enforces the result.

The vendor must implement the Azure Databricks external policy API. External service policies return `ALLOW` or `DENY` only: they can't hold a call for approval or redact content. They fail closed, so an unreachable or slow vendor endpoint denies the call. See [Enforce a partner guardrail with an external service policy](<../external_policies/_index.md>).

## Supported services

You can attach service policies to the following Unity Catalog service securables:

- [**MCP Services**](<../../12_Unity_Gateway/govern_mcp_service/_index.md>): managed, external, and custom MCP servers.
- [**Model Services**](<../../12_Unity_Gateway/model_services/_index.md>): hosted and external LLM endpoints.
- [**Model Provider Services**](<../../12_Unity_Gateway/model_provider_services.md>): governed external model providers.
