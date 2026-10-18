---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy/01_Choose_a_policy_type"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy - Choose a policy type

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/8 of [Create and attach a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Policy type | Use it for | What you provide |
| --- | --- | --- |
| [Built-in guardrail](#use-a-built-in-policy) | Common risks, such as unsafe content, jailbreak attempts, hallucinations, and sensitive data. | Nothing. You select the guardrail and attach it. |
| [Custom LLM-as-a-judge](#create-an-llm-as-a-judge-policy) | Semantic rules that you can describe in plain language, such as keeping an assistant on topic. | A prompt that describes what to flag. |
| [Custom SQL function](#create-a-sql-policy) | Deterministic rules, such as checks on tool names, tool arguments, or the caller's identity, and holding a call for human approval (`ASK`). | A SQL user-defined function (UDF) registered in Unity Catalog. |
| [External](#use-an-external-service-policy) | Enforcing the decisions of a third-party guardrail vendor that you already use. | A Unity Catalog HTTP connection to the vendor's endpoint. |

Start with a built-in guardrail when one covers your risk. For a rule that no built-in covers, use a custom LLM-as-a-judge policy, or a SQL function when the rule must be deterministic or depends on who is calling.

You can attach more than one policy to a service. Each attachment has a priority (rank), and a `DENY` at one rank stops evaluation of all later ranks. On the input phase, ranks are evaluated in ascending order (lowest first). On the output phase, they're evaluated in the reverse order. Policies at the same rank can all run even after one of them denies. See [Order of evaluation](<../service_policies/04_Order_of_evaluation.md#order-of-evaluation>).
