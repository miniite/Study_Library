---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy/03_Attach_a_built_in_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy - Attach a built-in policy

[← Prerequisites](<02_Prerequisites.md>) · [Create an LLM-as-a-judge policy →](<04_Create_an_LLM_as_a_judge_policy.md>) · section 3/8 of [Create and attach a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides built-in service policies under the `system.ai` namespace, such as `system.ai.block_unsafe_content` to block unsafe or harmful content. They cover common risks without any code. For the full list of built-in policies, and a note on how they appear in Unity Catalog, see [Built-in service policies](<../service_policies/05_Built_in_service_policies.md#built-in-service-policies>).

The following steps attach the **Unsafe Content** guardrail to a service:

1. In the workspace sidebar, click **AI Gateway**.
2. Select the service to govern: a model service on the **Models** tab, a model provider service on the **Providers** tab, or an MCP service on the **MCPs** tab.
3. Open the **Policies** tab, then click **New policy**.
4. Enter a **Name** for the policy, such as `block_unsafe_content`.
5. In **Guardrail type**, select a built-in guardrail, such as **Unsafe Content** or **Jailbreak**.
6. Set the **Rank** to control evaluation order. The lowest rank runs first on the request and last on the response.
7. Under **Phase**, select where the policy runs: **Input guardrails** (ON CALL, before the service is invoked), **Output guardrails** (ON RESULT, after it responds), or both. Some built-in guardrails run in only one phase, such as jailbreak detection on input and hallucination detection on output.
8. (Optional) On a model service or model provider service, set the **Conversation window**: how many recent conversation turns the judge evaluates on the request. It defaults to 10 turns. Set it to 1 to judge only the latest message, or select **Evaluate the entire conversation**.
9. (Optional) Expand **Advanced options**. The **Evaluator model service** that runs the check (the LLM judge) is preselected. To use a different one, select it here. You need `EXECUTE` on the model service you choose, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. To record verdicts without blocking, set **Mode** to **Log**.
10. Click **Create policy**.

The policy appears on the service's **Policies** tab. Allow a short time for it to propagate before you test.

Built-in guardrails don't take any policy-specific configuration. You set only the standard **Phase**, **Rank**, **Evaluator model service**, and **Mode** fields. The deterministic **Sensitive Data Detection** guardrail is the exception: it also takes classification tags and an action. See [Detect sensitive data with a service policy](<../detect_sensitive_data/_index.md>).
