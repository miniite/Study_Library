---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/04_Order_of_evaluation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - Order of evaluation

[← Evaluation points](<03_Evaluation_points.md>) · [Built-in service policies →](<05_Built_in_service_policies.md>) · section 4/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can attach more than one service policy to a service. Each attachment has a **rank** (priority), and a `DENY` at one rank stops evaluation of all later ranks. Azure Databricks evaluates ranks in ascending order on the **input** phase (ON CALL, lowest rank first) and in the reverse order on the **output** phase (ON RESULT). Policies at the same rank keep the order you attached them on both phases. Use rank to control which checks run first.

### Evaluation within a rank

Azure Databricks evaluates policies at the same rank in two stages:

1. **Blocking LLM-as-a-judge policies run in parallel.** These are the built-in and custom LLM-as-a-judge policies that block (`DENY`) content, such as unsafe-content detection. Because they are the model-backed checks, running them concurrently means their added latency is roughly that of the slowest single evaluation, not their sum.
2. **The remaining policies then run sequentially**, but only if no policy in the first stage returned `DENY`. This stage covers custom SQL policies, external service policies, the `system.ai.detect_sensitive_data` built-in policy, and policies that pause for approval (`ASK`), including an LLM-as-a-judge policy set to ask instead of block. They run in the order you attached them, with no fixed order by policy type. `ASK` pauses an input call only for MCP Services. For Model Services and Model Provider Services, `ASK` blocks the request or response.

A `DENY` in the parallel stage skips the sequential stage. The sequential stage doesn't stop at a `DENY`: every policy in it runs, even after one returns `DENY`. For example, a custom SQL policy that denies a request doesn't stop a later external service policy at the same rank from sending the content to its vendor. When more than one policy denies, the caller sees the reason from the first `DENY` in attachment order. A `DENY` in either stage stops all later ranks, so to skip a policy when another one denies, put the denying policy at a rank that's evaluated first.

Because Azure Databricks parallelizes the slow model-backed checks, stacking several blocking guardrails on a service doesn't multiply their latency.

The following diagram shows where the two phases sit around a service and what each decision does:

![Service policies check a request in the input phase (ON CALL) before the AI service, and check the response in the output phase (ON RESULT) after it. Both phases can ALLOW or DENY. For MCP Services, the input phase can also ASK for user approval.](<../../_media/service_policy_phases_fd3106_c5b7ff.png>)

To see the policies attached to a specific service and the order they run in, open the service's **Policies** tab and click **See execution flow**.
