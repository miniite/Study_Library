---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_conversations/01_Prerequisites_Two_approaches"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate conversations - Prerequisites + Two approaches

[← overview](<_index.md>) · [Evaluate pre-generated conversations →](<02_Evaluate_pre_generated_conversatio.md>) · section 1/5 of [Evaluate conversations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Evaluate multi-turn conversation sessions in MLflow using specialized scorers for conversation completeness, user frustration, and dialogue quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Install MLflow 3.10.0 or later:

```bash
pip install --upgrade 'mlflow[databricks]>=3.10'
```

Your agent must be instrumented to track session IDs on traces. See [Track users and sessions](https://mlflow.org/docs/latest/genai/tracing/track-users-sessions/) for how to set session IDs on your traces.

MLflow supports two approaches for evaluating conversations:

- **[Evaluate pre-generated conversations](#evaluate-pre-generated-conversations)**: Evaluate existing conversations that have already been traced. Use this approach when you have:

  - Production conversation data to analyze
  - Pre-recorded test conversations from QA or user studies
  - Conversations from a previous agent version for comparison
- **[Simulate conversations during evaluation](#simulate-conversations-during-evaluation)**: Generate new conversations by simulating user interactions with your agent. Use this approach when you want to:

  - Test a new agent version systematically with consistent scenarios
  - Generate diverse test scenarios at scale
  - Stress-test your agent with specific user behaviors and edge cases

## Why evaluate at the session level

Traditional single-turn evaluation assesses each agent response independently. However, conversational agents require evaluation at the session level to capture:

- **User frustration**: Did the user become frustrated? Was it resolved?
- **Conversation completeness**: Were all user questions answered by the end of the conversation?
- **Knowledge retention**: Does the agent remember information from earlier in the conversation?
- **Dialogue coherence**: Does the conversation flow naturally?

Multi-turn evaluation addresses these needs by grouping traces into conversation sessions and applying judges that analyze the entire conversation history.
