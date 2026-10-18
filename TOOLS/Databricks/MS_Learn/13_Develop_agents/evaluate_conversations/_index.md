---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_conversations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate conversations

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations)

<!-- explainer:start -->
> **From Microsoft Learn** - Evaluate multi-turn conversation sessions in MLflow using specialized scorers for conversation completeness, user frustration, and dialogue quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Conversation evaluation enables you to assess entire conversation sessions rather than individual turns. This is essential for evaluating conversational AI systems where quality emerges over multiple interactions, such as user frustration patterns, conversation completeness, or overall dialogue coherence.

Multi-turn judges can be used both for offline evaluation during development (as described on this page) and for [continuous monitoring in production](<../production_monitoring/_index.md>).

Note

Multi-turn evaluation is [experimental](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). The API and behavior might change in future releases.

## Sections (read in order)

1. [Prerequisites + Two approaches](<01_Prerequisites_Two_approaches.md>)
2. [Evaluate pre-generated conversations](<02_Evaluate_pre_generated_conversatio.md>)
3. [Simulate conversations during evaluation](<03_Simulate_conversations_during_eval.md>)
4. [Multi-turn judges](<04_Multi_turn_judges.md>)
5. [Additional resources](<05_Additional_resources.md>)
