---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/conversation_simulation/03_Defining_test_cases"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Conversation simulation - Defining test cases

[← Quick start](<02_Quick_start.md>) · [Generate test cases from existing conversations →](<04_Generate_test_cases_from_existing.md>) · section 3/6 of [Conversation simulation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Generate synthetic multi-turn conversations in MLflow to test conversational agents using scenarios defined with goals and personas, then evaluate conversation quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each test case represents a conversation scenario. Test cases support three fields:

| Field | Required | Description |
| --- | --- | --- |
| `goal` | Yes | What the simulated user is trying to accomplish |
| `persona` | No | Description of the user's personality and communication style |
| `context` | No | Additional kwargs passed to your predict function |

### Goal

The goal describes what the simulated user wants to achieve. It should be specific enough to guide the conversation but open-ended enough to allow natural dialogue. Good goals describe the expected outcome so the simulator knows when the user's intent has been accomplished:

```python
# Good goals - specific, actionable, and describe expected outcomes
{"goal": "Successfully configure MLflow tracking for a distributed training job"}
{"goal": "Understand when to use experiments vs. runs in MLflow"}
{"goal": "Identify and fix why model artifacts aren't being logged"}

# Less effective goals - too vague, no expected outcome
{"goal": "Learn about MLflow"}
{"goal": "Get help"}
```

### Persona

The persona shapes how the simulated user communicates. If not specified, a default helpful user persona is used:

```python
# Technical expert who asks detailed questions
{
    "goal": "Reduce model serving latency below 100ms",
    "persona": "You are a senior ML engineer who asks precise technical questions",
}

# Beginner who needs more guidance
{
    "goal": "Successfully set up experiment tracking",
    "persona": "You are new to MLflow and need step-by-step explanations",
}

# Frustrated user testing agent resilience
{
    "goal": "Fix a deployment blocking production",
    "persona": "You are impatient because this is blocking a release",
}
```

### Context

The context field passes additional parameters to your predict function. This is useful for:

- Passing user identifiers for personalization
- Providing session state or configuration
- Including metadata your agent needs

```python
{
    "goal": "Get personalized model recommendations",
    "context": {
        "user_id": "enterprise_user_42",  # user_id is passed to predict_fn via kwargs
        "subscription_tier": "premium",
        "preferred_framework": "pytorch",
    },
}
```

## Define test cases

The simplest way to define test cases is as a list of dictionaries or a DataFrame:

```python
test_cases = [
    {"goal": "Successfully configure experiment tracking"},
    {"goal": "Debug a deployment error", "persona": "Senior engineer"},
    {"goal": "Set up a CI/CD pipeline for ML", "context": {"team": "platform"}},
]

simulator = ConversationSimulator(test_cases=test_cases)
```

You can also use a DataFrame:

```python
import pandas as pd

df = pd.DataFrame(
    [
        {"goal": "Successfully configure experiment tracking"},
        {"goal": "Debug a deployment error", "persona": "Senior engineer"},
        {"goal": "Set up a CI/CD pipeline for ML"},
    ]
)

simulator = ConversationSimulator(test_cases=df)
```
