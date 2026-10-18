---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_conversations/03_Simulate_conversations_during_eval"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate conversations - Simulate conversations during evaluation

[← Evaluate pre-generated conversations](<02_Evaluate_pre_generated_conversatio.md>) · [Multi-turn judges →](<04_Multi_turn_judges.md>) · section 3/5 of [Evaluate conversations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Evaluate multi-turn conversation sessions in MLflow using specialized scorers for conversation completeness, user frustration, and dialogue quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Generate new conversations by simulating user interactions. This enables testing different agent versions with consistent goals and personas.

```python
import mlflow
from mlflow.genai.simulators import ConversationSimulator
from mlflow.genai.scorers import ConversationCompleteness, Safety

# Define test scenarios
simulator = ConversationSimulator(
    test_cases=[
        {"goal": "Successfully set up experiment tracking"},
        {"goal": "Identify the root cause of a deployment error"},
        {
            "goal": "Understand how to implement model versioning",
            "persona": "You are a beginner who needs detailed explanations",
        },
    ],
    max_turns=5,
)

# Your agent's predict function
def predict_fn(input: list[dict], **kwargs) -> str:
    # input is the conversation history
    response = your_agent.chat(input)
    return response

# Simulate conversations and evaluate
results = mlflow.genai.evaluate(
    data=simulator,
    predict_fn=predict_fn,
    scorers=[
        ConversationCompleteness(),
        Safety(),
    ],
)
```

For complete documentation on conversation simulation, including test case definition, predict function interfaces, and configuration options, see [Conversation simulation](<../conversation_simulation/_index.md>).
