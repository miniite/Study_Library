---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/02_Policy_decisions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - Policy decisions

[← How service policies complement Unity Catalog grants](<01_How_service_policies_complement_Un.md>) · [Evaluation points →](<03_Evaluation_points.md>) · section 2/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A service policy evaluates the content of a request or response and returns one of three outcomes:

- **ALLOW**: the interaction proceeds.
- **DENY**: the policy blocks the interaction. Instead of an error status, Azure Databricks returns a successful (HTTP 200) response. The assistant turn carries a short message naming the service policy that blocked, and a top-level `databricks_service_policy` object carries the structured detail, including the block `reason`. Returning the block as a normal turn keeps conversational clients that resend the full history, such as coding agents, from re-triggering the same block on every later turn.
- **ASK**: on an MCP Service, the policy pauses a request for user approval before the tool runs. Use this action when a user must approve a sensitive operation, such as a destructive MCP tool call. For external agents calling an MCP Service, the approval prompt is delivered through MCP URL-mode elicitation. If a custom SQL or Python policy returns `ASK` for a Model Service or Model Provider Service, Azure Databricks blocks the request or response because these services cannot ask the user for approval. See [Write a decision policy](<../create_service_policy/_index.md>).

A custom policy is either a SQL user-defined function (UDF) that receives the interaction event (which includes the actor and the request or response content) and returns a decision result, or an LLM-as-a-judge policy that classifies the content against criteria you write in natural language. Built-in policies are managed by Azure Databricks, and an [external service policy](#external-service-policies) sends the content to a third-party guardrail service that returns the decision.
