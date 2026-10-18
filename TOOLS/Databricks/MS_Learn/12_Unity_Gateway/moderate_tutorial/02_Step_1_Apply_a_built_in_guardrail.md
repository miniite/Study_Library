---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/moderate_tutorial/02_Step_1_Apply_a_built_in_guardrail"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add service policy guardrails to a model service - Step 1: Apply a built-in guardrail

[← Prerequisites](<01_Prerequisites.md>) · [Step 2: Add a custom request policy →](<03_Step_2_Add_a_custom_request_policy.md>) · section 2/5 of [Tutorial: Add service policy guardrails to a model service](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Tutorial: add built-in and custom service policy guardrails to a Model Service in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/moderate-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Built-in guardrails are managed LLM-judge checks. You select one from the **Guardrail type** menu; the evaluator model service that runs the check (the LLM judge) is preselected for you. The available guardrails are:

- **Unsafe Content** (`system.ai.block_unsafe_content`): denies unsafe or harmful content.
- **Jailbreak** (`system.ai.block_jailbreak`): denies prompt-injection and jailbreak attempts (requests only).
- **Hallucination** (`system.ai.block_hallucination`): denies hallucinated responses (responses only).

Attach the unsafe-content guardrail to your model service:

1. In the workspace sidebar, click **AI Gateway**.
2. On the **Models** tab, select your model service (`main.default.team_chat`).
3. Open the **Policies** tab, then click **New policy**.
4. Enter a **Name**, such as `block-unsafe-content`.
5. Under **Applied to**, keep **All account users**, or scope the policy to specific principals.
6. In **Guardrail type**, select **Unsafe Content**.
7. Set **Rank** to `1`. Rank sets the evaluation order: the lowest rank runs first on the request and last on the response.
8. Under **Phase**, select both **Input guardrails (Before the Model)** and **Output guardrails (After the Model)**, so the guardrail runs on requests and responses.
9. Click **Create policy**.

The guardrail uses a preselected **Evaluator model service** (the LLM judge that runs the check). To use a different model, expand **Advanced options** before creating the policy. You need `EXECUTE` on the model service you select, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema.

Note

After you attach or change a policy on a Model Service, allow a short time for the change to take effect before testing. During the service policies beta, it can take a couple of minutes to propagate.
