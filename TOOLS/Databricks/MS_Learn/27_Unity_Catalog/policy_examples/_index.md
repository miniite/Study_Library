---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Service policy examples

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples)

<!-- explainer:start -->
> **From Microsoft Learn** - Custom service policy examples for Unity Catalog: deterministic SQL policies and LLM-as-a-judge classifiers that govern AI model and MCP requests.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/policy-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account console **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

These custom service policy examples cover common governance scenarios for AI model and MCP services. They fall into two kinds of custom policy:

- **Deterministic SQL policies**: a SQL function that makes an exact, rule-based decision (a tool name, an argument value, a request tag, a keyword, a length). Use these when the rule is precise and repeatable.
- **LLM-as-a-judge policies**: a natural-language classifier that an evaluator model applies to the request or response. Use these when the check is semantic (intent, topic, tone) and no exact rule captures it.

For the end-to-end procedure to author and attach a policy, see [Create and attach a service policy](<../create_service_policy/_index.md>). For the `event` fields, the return value, and the supported SQL subset, see [Service policy function reference](<../policy_function_reference.md>). For the built-in guardrails that cover PII, unsafe content, jailbreak, and hallucination without custom code, see [Built-in service policies](<../service_policies/05_Built_in_service_policies.md#built-in-service-policies>).

## Sections (read in order)

1. [Deterministic SQL policy examples](<01_Deterministic_SQL_policy_examples.md>)
2. [LLM-as-a-judge policy examples](<02_LLM_as_a_judge_policy_examples.md>)
3. [Multi-turn LLM-as-a-judge examples](<03_Multi_turn_LLM_as_a_judge_examples.md>)
4. [Use OpenJev as the evaluator](<04_Use_OpenJev_as_the_evaluator.md>)
