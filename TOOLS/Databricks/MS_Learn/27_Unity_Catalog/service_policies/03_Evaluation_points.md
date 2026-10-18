---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/03_Evaluation_points"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - Evaluation points

[← Policy decisions](<02_Policy_decisions.md>) · [Order of evaluation →](<04_Order_of_evaluation.md>) · section 3/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks evaluates a service policy at two points in every interaction:

- Input (ON CALL): Before Azure Databricks invokes the service, against the request. Use this phase to inspect requests before they reach the underlying service. For example, block a request that invokes a destructive MCP tool, or deny a prompt that contains PII before it reaches a model.
- Output (ON RESULT): After the service responds, against the response. Use this phase to inspect responses before they return to the caller. For example, block a response that contains hallucinated content or sensitive data.

A custom SQL policy function runs at both points. It inspects the current phase (`event:type`) and decides how to act, so a single policy can govern the request, the response, or both. To act on only one phase, branch on `event:type` in the function body. Built-in policies and custom LLM-as-a-judge policies are scoped with a **Phase** setting instead, and some built-in policies run in only one phase (for example, jailbreak detection runs only on the input phase and hallucination detection only on the output phase). External service policies are also scoped by phase: you choose the input phase, the output phase, or both when you attach one.
