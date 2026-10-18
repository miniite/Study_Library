---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_sessions/05_Retrieve_feedback_responses"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling sessions - Retrieve feedback responses

[← Add traces to sessions](<04_Add_traces_to_sessions.md>) · [Manage assigned users →](<06_Manage_assigned_users.md>) · section 5/8 of [Create and manage labeling sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - MLflow labeling sessions organize a set of traces for domain experts to review in the Review App, so you can collect expert feedback and curate evaluation datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After reviewers complete a labeling session, MLflow stores their responses as `Assessments` on the traces in the session. You can retrieve them in the UI or with the MLflow API.

### UI

Open the **Experiments** UI, click the labeling session, then click the request. Click **Assessments** at the upper right to view each reviewer's responses. For screenshots, see [View sessions using the UI](#view-using-ui).

### API

Use `mlflow.search_traces()` with the session's `mlflow_run_id`. The returned DataFrame includes an `assessments` column containing each reviewer's labels.

```python
import mlflow

traces = mlflow.search_traces(run_id=session.mlflow_run_id)
print(traces[["trace_id", "assessments"]])
```

For API details, see [`mlflow.search_traces`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.search_traces).
