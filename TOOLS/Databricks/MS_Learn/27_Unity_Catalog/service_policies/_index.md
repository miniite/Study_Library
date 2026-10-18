---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables

**Learn page, split into 9 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Service policies let you govern the content of interactions with AI services registered in Unity Catalog — including **external** MCP servers and models from any provider, not just Azure Databricks-hosted ones. Unity Catalog grants determine *whether* a principal can call a service. Service policies govern *how* that interaction proceeds, based on the content of the request and response and on who is making the call.

Service policies are the mechanisms you use to implement guardrails for AI services. If you're looking to add guardrails, such as blocking PII, prompt injection, or unsafe content, service policies are the mechanism: Azure Databricks has built-in guardrails for common risks, you can write custom policies for rules specific to your organization, and you can enforce a third-party guardrail vendor's decisions with an external service policy.

This matters most when agents act on behalf of users. An agent inherits everything the user can access, and services often reach external systems. Service policies let you set guardrails on that activity. For example, you can require user consent before an agent pushes code to a Git repository through an MCP Service, deny a model response that contains personally identifiable information (PII), or block unsafe content.

Custom policies can also check and enforce the presence or absence of caller-supplied request tags. See [Require an eligible project](<../policy_examples/_index.md>) and the [request tags reference](<../policy_function_reference.md#request-tags>).

Service policies are one of three kinds of [attribute-based access control (ABAC) policy](<../abac.md>) in Unity Catalog:

- [ABAC GRANT policies](<../grant_policies/_index.md>) grant Unity Catalog privileges on securables whose governed tags match a condition. They control whether a principal can reach an object.
- [Row filter and column mask policies](<../policies/_index.md>) control which rows and columns a principal sees in a table.
- Service policies govern the content of each request and response to an AI service, to allow or deny it. On an MCP Service, a policy can also hold an input request for approval.

ABAC GRANT policies are access control. Row filter and column mask policies and service policies are *content* policies, which govern what happens after a principal has access. Like a row filter or column mask, a custom SQL service policy references a Unity Catalog function that contains the governance logic and attaches it to a securable.

## Sections (read in order)

1. [How service policies complement Unity Catalog grants](<01_How_service_policies_complement_Un.md>)
2. [Policy decisions](<02_Policy_decisions.md>)
3. [Evaluation points](<03_Evaluation_points.md>)
4. [Order of evaluation](<04_Order_of_evaluation.md>)
5. [Built-in service policies](<05_Built_in_service_policies.md>)
6. [How built-in service policies work](<06_How_built_in_service_policies_work.md>)
7. [External service policies](<07_External_service_policies.md>)
8. [Fail-closed behavior](<08_Fail_closed_behavior.md>)
9. [Limitations](<09_Limitations.md>)
