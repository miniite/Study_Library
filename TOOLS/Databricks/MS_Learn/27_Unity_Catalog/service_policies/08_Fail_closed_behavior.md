---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/08_Fail_closed_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - Fail-closed behavior

[← External service policies](<07_External_service_policies.md>) · [Limitations →](<09_Limitations.md>) · section 8/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Service policy evaluation uses fail-closed semantics. When you attach a policy through the Unity Gateway, Azure Databricks validates it at attach time, and any error during evaluation results in `DENY`. Errors include user errors in the policy function, system errors, missing fields in the request context, and timeouts. For an [external service policy](<../external_policies/07_Fail_closed_behavior.md#fail-closed-behavior>), errors also include a vendor endpoint that is unreachable, returns an error, or returns a verdict other than `ALLOW` or `DENY`.

A misconfigured or broken policy blocks the interaction rather than allowing it through.

A policy in **Log** mode is non-enforcing. It records what the policy would have decided without blocking the interaction, so even a would-be `DENY` lets the request proceed. Request validation still applies, including [request-tag validation](<../policy_function_reference.md#request-tags>).
