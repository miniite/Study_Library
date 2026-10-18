---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/conversation_simulation/01_Prerequisites_Why_simulate_convers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Conversation simulation - Prerequisites + Why simulate conversations?

[← overview](<_index.md>) · [Quick start →](<02_Quick_start.md>) · section 1/6 of [Conversation simulation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Generate synthetic multi-turn conversations in MLflow to test conversational agents using scenarios defined with goals and personas, then evaluate conversation quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Install MLflow 3.10.0 or later:

```bash
pip install --upgrade 'mlflow[databricks]>=3.10'
```

| Aspect | Manual test data | Conversation simulation |
| --- | --- | --- |
| **Version testing** | Can't retest new agent versions with same conversations | Replay identical scenarios across agent versions |
| **Coverage** | Limited by human creativity and time | Generate diverse edge cases at scale |
| **Consistency** | Variations in manual test creation | Reproducible test scenarios with defined goals |
| **Scale** | Time-consuming to create many test cases | Generate hundreds of conversations instantly |
| **Maintenance** | Must manually update test data | Regenerate conversations when requirements change |

Conversation simulation addresses these challenges by programmatically generating conversations based on defined goals and personas, enabling:

- **Systematic evaluation**: Test different agent versions with consistent goals and personas
- **Red-teaming**: Stress-test agents with diverse user behaviors at scale
- **Rapid iteration**: Generate new test conversations instantly when requirements change

## Workflow

1. **Define test cases or extract from existing conversations** - Specify goals, personas, and context for each simulated conversation, or generate them from production sessions.
2. **Create simulator** - Initialize `ConversationSimulator` with your test cases and configuration.
3. **Define your agent** - Implement your agent in a function that accepts conversation history.
4. **Run evaluation** - Pass the simulator to `mlflow.genai.evaluate()` with your scorers.
