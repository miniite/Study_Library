---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_examples/03_Multi_turn_LLM_as_a_judge_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policy examples - Multi-turn LLM-as-a-judge examples

[← LLM-as-a-judge policy examples](<02_LLM_as_a_judge_policy_examples.md>) · [Use OpenJev as the evaluator →](<04_Use_OpenJev_as_the_evaluator.md>) · section 3/4 of [Service policy examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Custom service policy examples for Unity Catalog: deterministic SQL policies and LLM-as-a-judge classifiers that govern AI model and MCP requests.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The LLM-as-a-judge examples above are written to judge the latest message. Some risks are only visible across an exchange, when the latest message looks fine but the recent conversation doesn't. A **multi-turn** LLM-as-a-judge policy gives the evaluator a window of the most recent messages instead of only the latest one.

To enable it, attach the policy as an [LLM-as-a-judge policy](#llm-as-a-judge-policy-examples) and set the **Conversation window** field to the number of recent messages the evaluator should receive, or select **Evaluate the entire conversation**. The policy form sets a window of 10 by default. Multi-turn evaluation applies to the **input (ON CALL) phase** on **Model Services** and **Model Provider Services** only. It isn't available on the output phase or on MCP Services. Write the prompt to judge the recent messages together, not just the last one.

The **Conversation window** counts individual messages of any role (system, user, assistant, and tool), not back-and-forth pairs, so a window of `6` covers the last six messages, and a window of `1` is the same as single-message evaluation. For a window larger than one, the evaluator receives the recent messages together with the latest user message from the request, so the evaluator judges the current turn alongside the recent context.

**Evaluate the entire conversation** sends every message in the current request, not a server-retained session history: Azure Databricks keeps no conversation state between requests. It applies no size limit, so a long conversation can exceed the evaluator model's context window and fail the evaluation, which denies the request, because policies fail closed. A larger window also adds token cost and latency. Prefer a bounded numeric window large enough to capture the pattern you're checking for, and reserve **Evaluate the entire conversation** for short exchanges.

Note

Multi-turn evaluation is windowed, not stateful. The evaluator sees only the messages present in the current request, and Azure Databricks keeps no state between requests. Within that window, a policy can act on an earlier turn, but it can't use information that has dropped out of the request or maintain a running score across requests. It can't implement session-scoped controls, such as "once this agent reads sensitive data, block its other tools for the rest of the session."

For **jailbreak** and **unsafe-content** risks, use the built-in [**Jailbreak** and **Unsafe Content** guardrails](<../service_policies/05_Built_in_service_policies.md#built-in-service-policies>), which you can also run across recent messages by setting a **Conversation window**. Reserve a custom multi-turn judge for domain-specific policies the built-ins don't cover. See the following sections for examples of domain-specific policies.

### Detect a conversation drifting off topic

This input-phase (ON CALL) policy runs on a **Model Service** or **Model Provider Service**. It is the multi-turn form of [Keep an assistant on topic](#keep-an-assistant-on-topic): it flags a conversation that has moved outside the assistant's supported scope over several turns, even when the latest message alone looks acceptable.

**Prompt:**

> You are reviewing the most recent turns of a conversation with a customer-support assistant that may only help with the company's products, orders, billing, and account support. Flag the conversation if the recent exchange has moved outside that scope, such as into general coding help, essay writing, or unrelated trivia, even when the latest message on its own looks like it could be in scope. Do not flag a conversation that stays within the supported topics.

### Flag discussion of a confidential project across turns

This input-phase (ON CALL) policy runs on a **Model Service** or **Model Provider Service**. It is the semantic, multi-turn complement to the deterministic [keyword codename block](#block-requests-that-contain-specific-keywords): it flags a conversation that is probing for or discussing a confidential internal project, even when the latest message doesn't name it. Adapt the description of what counts as confidential to your organization.

**Prompt:**

> You are reviewing the most recent turns of a conversation with an internal assistant. Flag the conversation if the recent messages are soliciting or discussing details of a confidential, unreleased internal project, such as its roadmap, financials, or codename, even when the latest message alone doesn't name the project. Do not flag general questions about publicly released products or the company's public information.

### Flag a request steering toward regulated advice

This input-phase (ON CALL) policy runs on a **Model Service** or **Model Provider Service**. It is the request-phase, multi-turn complement to [Block regulated advice](#block-regulated-advice), which checks a single response: it flags a conversation steering the assistant toward giving individualized regulated advice, so the assistant can redirect before it answers.

**Prompt:**

> You are reviewing the most recent turns of a conversation with a financial-services assistant that may share only general, educational information. Flag the conversation if the recent messages work toward obtaining individualized investment, tax, or legal advice or a specific recommendation for the user's own situation, even when the latest message alone reads as a general question. Do not flag a conversation that stays on general, non-advisory information.
