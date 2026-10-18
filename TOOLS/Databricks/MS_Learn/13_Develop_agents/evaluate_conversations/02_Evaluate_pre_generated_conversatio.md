---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_conversations/02_Evaluate_pre_generated_conversatio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate conversations - Evaluate pre-generated conversations

[← Prerequisites + Two approaches](<01_Prerequisites_Two_approaches.md>) · [Simulate conversations during evaluation →](<03_Simulate_conversations_during_eval.md>) · section 2/5 of [Evaluate conversations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Evaluate multi-turn conversation sessions in MLflow using specialized scorers for conversation completeness, user frustration, and dialogue quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/evaluate-conversations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Evaluate conversations that have already been traced. This is useful for evaluating production data or pre-recorded test conversations.

### Step 1: Tag traces with session IDs

When building your agent, set session IDs on traces to group them into conversations:

```python
import mlflow

@mlflow.trace
def my_chatbot(question, session_id):
    mlflow.update_current_trace(
        tags={"mlflow.trace.session": session_id}
    )
    # ... your chatbot logic
```

For complete documentation on tracking sessions, see [Track users and sessions](https://mlflow.org/docs/latest/genai/tracing/track-users-sessions/).

### Step 2: Retrieve and evaluate sessions

Get traces from your experiment and pass them to `mlflow.genai.evaluate`. MLflow automatically groups traces by session ID:

```python
from mlflow.genai.scorers import ConversationCompleteness, UserFrustration

# Get traces from your experiment
traces = mlflow.search_traces(
    filter_string="attributes.status = 'OK'",
    return_type="list",
)

# Evaluate the conversations
# MLflow automatically groups traces by their session ID tag
results = mlflow.genai.evaluate(
    data=traces,
    scorers=[
        ConversationCompleteness(),  # Did the agent answer all questions?
        UserFrustration(),           # Did the user become frustrated?
    ],
)
```

You can also retrieve complete sessions directly using `mlflow.search_sessions`:

```python
import mlflow

# Get complete sessions (each session is a list of traces)
sessions = mlflow.search_sessions(
    locations=["<your-experiment-id>"],
    max_results=50,
)

# Flatten for evaluation
all_traces = [trace for session in sessions for trace in session]

results = mlflow.genai.evaluate(
    data=all_traces,
    scorers=[ConversationCompleteness(), UserFrustration()],
)
```
