---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/service_policies/06_How_built_in_service_policies_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policies for AI securables - How built-in service policies work

[← Built-in service policies](<05_Built_in_service_policies.md>) · [External service policies →](<07_External_service_policies.md>) · section 6/9 of [Service policies for AI securables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn how service policies, a type of ABAC policy, implement guardrails on AI services in Unity Catalog, governing the content of requests and responses with built-in, custom, and external policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Built-in service policies are LLM-as-a-judge checks: each runs a Azure Databricks-curated prompt against an evaluator model to decide whether the content violates the policy.

![Built-in service policy evaluation: Databricks sends the policy prompt and extracted message to the evaluator model, which returns a flagged verdict](<../../_media/llm_as_a_judge_guardrail_evaluation_a202_e577ac.png>)

### The evaluator model service

Each built-in service policy runs its prompt on an **evaluator model service**, the model that judges the content. Azure Databricks preselects a default evaluator, so no setup is required. To use a different model, expand **Advanced options** when you attach the policy and select one. You need `EXECUTE` on the model service you choose, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. See [Grant access to a model service](<../../12_Unity_Gateway/model_services/03_Grant_access_to_a_model_service.md#grant-access-to-a-model-service>). Azure Databricks checks this access when you attach the policy, so callers of the protected service don't need access to the evaluator. The evaluator is separate from the service you're protecting, so a policy can judge a request to one model service using a different model as the evaluator.

Azure Databricks maintains the policy's prompt, which is read-only. You can view it under **Prompt** when you attach the policy to see the exact criteria the evaluator applies.

### What the evaluator receives

When a built-in service policy runs, Azure Databricks sends the evaluator a request with two parts:

- A **system message** that contains the policy prompt and an output contract (described in the following section).
- A **user message** that contains the content under evaluation. On the input phase, it's the latest user message on a model or model provider service, together with a window of recent conversation turns (see below), or the tool call and its arguments on an MCP service. On the output phase, it's the model's reply.

The evaluator doesn't see image or audio content. On the output phase and on MCP services, it judges only that single extracted item.

On the input phase of model and model provider services, the evaluator also receives a window of recent conversation turns, so it can catch patterns that build up across a conversation, such as gradual escalation. When you create a policy in the policy form, the **Conversation window** defaults to the last 10 turns. You can change the number, set it to 1 to judge only the latest message, or select **Evaluate the entire conversation**. A policy that has no conversation window set judges only the latest message.

### Output contract

Azure Databricks automatically appends a JSON output contract to the policy prompt, so the evaluator returns a structured decision instead of free text. The evaluator returns:

- `flagged` (boolean): `true` if the content violates the policy's criteria.
- `confidence` (float, `0.0` to `1.0`, optional): the evaluator's confidence in the decision.
- `reason` (string): a short explanation of why the content was flagged. Returned when `flagged` is `true`.

When the evaluator returns `flagged: true`, Azure Databricks blocks the interaction by default. On an MCP service, a policy configured to ask instead pauses the request for human approval before the tool runs. Because Azure Databricks applies the contract for you, built-in service policies need no configuration beyond the phase and rank.

An OpenJev evaluator doesn't use this contract. It answers a flag-or-allow question instead and returns no `reason`. See [Use OpenJev as the evaluator](<../policy_examples/_index.md>).

The evaluator is a model, so its verdicts are non-deterministic, and the `reason` is short free text rather than structured data. To see which policies ran on a request and what each decided, use the [unified trace table](<../../12_Unity_Gateway/unified_trace_table/_index.md>). To also see a judge's `confidence` and the exact content it judged, enable an inference table on the evaluator model service. See [Debug and audit a policy decision](<../create_service_policy/08_Debug_and_audit_a_policy_decision.md#debug-and-audit-a-policy-decision>).

### Evaluation cost

Azure Databricks doesn't charge a separate fee for built-in service policies. Each evaluation is billed like any other call to the evaluator model service, so the cost depends on how that model is served. The tokens billed for each evaluation cover the policy prompt, the output contract, the extracted message, and the evaluator's response. To limit overhead, keep the number of policies per phase small and prefer a low-latency evaluator model.
