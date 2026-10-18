---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/01_How_service_policies_complement_Un"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - How service policies complement Unity Catalog grants

[← overview](<_index.md>) · [Policy decisions →](<02_Policy_decisions.md>) · section 1/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog privileges and service policies address different governance questions and operate at different enforcement points.

| **Aspect** | **Unity Catalog privileges** | **Service policies** |
| --- | --- | --- |
| Question answered | Can this principal call this service? | How must this interaction proceed? |
| Inputs | Principal identity and granted privileges | Request content, response content, request tags, tool annotations, and actor context |
| Enforcement point | Before the request reaches the service | Before the service is invoked (input phase, ON CALL) and after the service responds (output phase, ON RESULT) |
| Granularity | Per principal, per securable | Per request, based on content and context |

Service policies don't replace Unity Catalog grants. A principal must first have the appropriate Unity Catalog privileges to call a service. Service policies then evaluate the content of each interaction to enforce additional governance rules.
