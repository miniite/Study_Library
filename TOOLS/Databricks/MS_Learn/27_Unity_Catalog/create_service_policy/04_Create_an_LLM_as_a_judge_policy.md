---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy/04_Create_an_LLM_as_a_judge_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy - Create an LLM-as-a-judge policy

[← Attach a built-in policy](<03_Attach_a_built_in_policy.md>) · [Create a SQL policy →](<05_Create_a_SQL_policy.md>) · section 4/8 of [Create and attach a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A custom LLM-as-a-judge policy uses an evaluator model to classify a request or response against criteria you describe in natural language. Use it for semantic checks that a deterministic rule can't express, such as whether a message is on topic or whether a response stays professional. You write the criteria as a prompt, not as code.

The following steps attach a policy that keeps a support assistant on topic:

1. In the workspace sidebar, click **AI Gateway**.
2. Select the service to govern: a model service on the **Models** tab, a model provider service on the **Providers** tab, or an MCP service on the **MCPs** tab.
3. Open the **Policies** tab, then click **New policy**.
4. Enter a **Name** for the policy, such as `keep_on_topic`.
5. In **Guardrail type**, select **Custom**.
6. Set the **Rank** to control evaluation order. The lowest rank runs first on the request and last on the response.
7. Under **Implementation**, select **LLM-as-a-judge**.
8. Under **Phase**, select where the policy runs: **Input guardrails** (ON CALL, before the service is invoked), **Output guardrails** (ON RESULT, after it responds), or both. An on-topic check like this one runs on the input.
9. Select an **Evaluator model service**. You need `EXECUTE` on the model service you choose, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema.
10. In **Prompt**, describe what the evaluator should flag and what it should leave alone. For example:

    > You are reviewing messages sent to a customer-support assistant that may only help with the company's products, orders, billing, and account support. Flag the message if it asks for something outside that scope, such as general coding help, writing essays, unrelated trivia, or using the assistant as a general-purpose chatbot. Do not flag a genuine product or support question.

    Don't write `ALLOW` or `DENY` in the prompt, and don't specify an output format. Azure Databricks appends a structured output contract to your prompt, so the evaluator returns a JSON verdict. When the evaluator flags the content, Azure Databricks blocks the interaction.
11. (Optional) On a model service or model provider service, set the **Conversation window**: how many recent conversation turns the judge evaluates on the request. It defaults to 10 turns. Set it to 1 to judge only the latest message, or select **Evaluate the entire conversation**. The window applies to input evaluation only.
12. (Optional) Expand **Advanced options** and set **Mode** to **Log** to record verdicts without blocking while you tune the prompt.
13. Click **Create policy**.

The policy appears on the service's **Policies** tab. Allow a short time for it to propagate before you test.

The evaluator is a model, so its verdicts are non-deterministic. Azure Databricks recommends starting in **Log** mode and reviewing the would-be verdicts in the [unified trace table](<../../12_Unity_Gateway/unified_trace_table/_index.md>). See [Non-determinism and dry-run testing](#non-determinism-and-dry-run-testing). For more prompts, best practices for writing them, and multi-turn examples, see [LLM-as-a-judge policy examples](<../policy_examples/02_LLM_as_a_judge_policy_examples.md#llm-as-a-judge-policy-examples>).
