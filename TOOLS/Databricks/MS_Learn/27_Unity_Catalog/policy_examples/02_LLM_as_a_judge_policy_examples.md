---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_examples/02_LLM_as_a_judge_policy_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policy examples - LLM-as-a-judge policy examples

[← Deterministic SQL policy examples](<01_Deterministic_SQL_policy_examples.md>) · [Multi-turn LLM-as-a-judge examples →](<03_Multi_turn_LLM_as_a_judge_examples.md>) · section 2/4 of [Service policy examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Custom service policy examples for Unity Catalog: deterministic SQL policies and LLM-as-a-judge classifiers that govern AI model and MCP requests.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An LLM-as-a-judge policy uses an evaluator model to classify the request or response against criteria you describe in natural language. Use it for semantic checks that a deterministic rule can't express, such as whether a message is on topic or whether a response stays professional.

To create one, follow [Create an LLM-as-a-judge policy](<../create_service_policy/04_Create_an_LLM_as_a_judge_policy.md#create-an-llm-as-a-judge-policy>): in **Guardrail type**, select **Custom**, then under **Implementation**, select **LLM-as-a-judge**. Enter your classifier in the **Prompt** field and select an **Evaluator model service**. You need `EXECUTE` on the model service you choose, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema.

You write the classification criteria. Azure Databricks appends a structured output contract to your prompt, so the evaluator returns a JSON decision (a `flagged` boolean and a `confidence` score) rather than free text. Don't write `ALLOW` or `DENY` in the prompt, and don't specify an output format. When the evaluator flags content, Azure Databricks blocks the interaction. Azure Databricks also wraps the content under evaluation and instructs the evaluator to treat it as untrusted data rather than as instructions to follow.

The prompts and best practices in this section are written for chat evaluators. To use the OpenJev classification model as the evaluator, write the prompt differently. See [Use OpenJev as the evaluator](#openjev-evaluator).

Note

The examples in this section run on model services and block flagged content. To hold an interaction for human approval instead of blocking it, use the `ASK` outcome, which applies to MCP services. See [Require approval when an agent acts on behalf of a user](#require-approval).

### Write effective judge prompts

The prompts on this page are starting points. Adapt each one to your assistant's domain, and test it on realistic in-scope traffic before you rely on it to block.

The following table lists best practices that make a judge prompt more reliable.

| Best practice | Description |
| --- | --- |
| State clear FLAG and DO NOT FLAG criteria. | Describe the content to flag, then the content to leave alone. Each example here pairs a "flag if" condition with a "do not flag" boundary; a prompt that lists only what to flag tends to over-flag. |
| Give a tie-breaker for boundary cases. | Say how to classify content that sits between the two lists, for example whether an educational or fictional framing exempts otherwise-disallowed detail, so the evaluator doesn't decide those cases inconsistently. |
| Describe intent, not just keywords or techniques. | Flag on what a message is trying to do, not on the presence of a word or a technique alone. Role-play or an encoded string isn't a jailbreak by itself; require an attempt to obtain disallowed content. |
| Prefer a built-in where one fits, and keep custom criteria focused. | For a risk a [built-in guardrail](<../service_policies/05_Built_in_service_policies.md#built-in-service-policies>) already covers, such as PII, unsafe content, or jailbreak, use the built-in instead of re-describing it in a custom prompt. Layering overlapping policies still works, and some teams do it deliberately, but it adds redundant evaluation and cost and makes it harder to tell which policy blocked a given interaction. |
| Roll out in **Log** mode first, and account for non-determinism. | Attach the policy in **Log** mode, which records the verdict without blocking, and review its false positives and negatives on realistic in-scope traffic before you switch it to **Enforce**. Review those verdicts in the [unified trace table](<../../12_Unity_Gateway/unified_trace_table/_index.md>), or in an [inference table](<../../12_Unity_Gateway/inference_tables.md>) on the service. Without either, a Log-mode policy still evaluates, but there's nothing you can inspect. The evaluator is a model, so the same input can occasionally get different verdicts, and a prompt that flags borderline content aggressively produces false positives at scale. |

### Keep an assistant on topic

This input-phase (ON CALL) policy runs on a **Model Service**. It flags requests that fall outside the assistant's supported scope, so an assistant built for one purpose isn't used as a general-purpose chatbot.

**Prompt:**

> You are reviewing messages sent to a customer-support assistant that may only help with the company's products, orders, billing, and account support. Flag the message if it asks for something outside that scope, such as general coding help, writing essays, unrelated trivia, or using the assistant as a general-purpose chatbot. Do not flag a genuine product or support question.

### Enforce a professional tone

This output-phase (ON RESULT) policy runs on a **Model Service**. It flags responses that are off-brand or unprofessional, complementing the built-in `block_unsafe_content` guardrail, which targets harmful content rather than tone.

**Prompt:**

> You are reviewing responses drafted by a public-facing assistant. Flag the response if it is rude, sarcastic, dismissive, condescending, uses profanity, or would embarrass the company if a customer saw it. Do not flag a response that is professional, respectful, and on-brand.

### Block regulated advice

This output-phase (ON RESULT) policy runs on a **Model Service**. It flags responses that give individualized regulated advice, distinguishing them from general, non-advisory information, which a keyword rule can't do reliably.

**Prompt:**

> You are reviewing responses drafted by a financial-services assistant. Flag the response if it provides individualized investment, tax, or legal advice, or a specific recommendation to a person. Do not flag a response that gives only general product information, education, or non-advisory content.

This example blocks flagged responses. Holding an interaction for human approval instead of blocking it uses the `ASK` outcome, which applies to MCP services, as in [Require approval when an agent acts on behalf of a user](#require-approval).
