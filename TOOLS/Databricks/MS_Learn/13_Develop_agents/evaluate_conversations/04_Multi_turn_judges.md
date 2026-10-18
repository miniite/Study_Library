---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_conversations/04_Multi_turn_judges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate conversations - Multi-turn judges

[← Simulate conversations during evaluation](<03_Simulate_conversations_during_eval.md>) · [Additional resources →](<05_Additional_resources.md>) · section 4/5 of [Evaluate conversations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Evaluate multi-turn conversation sessions in MLflow using specialized scorers for conversation completeness, user frustration, and dialogue quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Built-in judges

MLflow provides built-in multi-turn judges for evaluating conversation quality. For the complete list and detailed documentation, see the [MLflow predefined scorers documentation](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/predefined/#multi-turn) and the [Scorers and LLM judges](<../scorers.md#multi-turn-judges>) page.

### Custom judges

Create custom multi-turn judges using [`make_judge`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.make_judge). Use the `{{ conversation }}` template variable to access the full conversation history:

```python
from mlflow.genai.judges import make_judge
from typing import Literal

# Create a custom multi-turn judge
politeness_judge = make_judge(
    name="politeness",
    instructions=(
        "Evaluate whether the assistant maintained a polite and professional "
        "tone throughout this conversation:\n\n{{ conversation }}\n\n"
        "Rate as 'consistently_polite', 'mostly_polite', or 'impolite'."
    ),
    feedback_value_type=Literal["consistently_polite", "mostly_polite", "impolite"],
)

# Get traces from your experiment
traces = mlflow.search_traces(
    filter_string="attributes.status = 'OK'",
    return_type="list",
)

# Use in evaluation
results = mlflow.genai.evaluate(
    data=traces,
    scorers=[politeness_judge],
)
```

The `{{ conversation }}` variable injects the complete conversation history in a readable format for the judge to analyze.

Note

The `{{ conversation }}` variable can only be used with `{{ expectations }}`, not with `{{ inputs }}`, `{{ outputs }}`, or `{{ trace }}`.

## How assessments are stored

Multi-turn assessments are stored on the **first trace** (chronologically) in each session. This design ensures:

- Assessments remain stable even as new turns are added to a conversation
- You can easily find conversation-level assessments by looking at session start traces
- The Sessions UI can efficiently display conversation metrics

Assessments include metadata identifying them as conversation-level:

- `session_id`: The session ID linking the assessment to the full conversation

## Working with specific sessions

To evaluate a specific session, use `mlflow.search_traces` with a filter string:

```python
import mlflow
from mlflow.genai.scorers import ConversationCompleteness, UserFrustration

# Get traces for a specific session using filter
traces = mlflow.search_traces(
    filter_string="tags.`mlflow.trace.session` = '<your-session-id>'",
    return_type="list",
)

# Evaluate the session
results = mlflow.genai.evaluate(
    data=traces,
    scorers=[ConversationCompleteness(), UserFrustration()],
)
```
