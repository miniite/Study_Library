---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_sessions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling sessions

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions)

<!-- explainer:start -->
> **From Microsoft Learn** - MLflow labeling sessions organize a set of traces for domain experts to review in the Review App, so you can collect expert feedback and curate evaluation datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Labeling sessions provide a structured way to gather feedback from domain experts on the behavior of your agents. A labeling session is a special type of MLflow run that contains a specific set of traces that you want domain experts to review using the MLflow Review App.

The goal of a labeling session is to collect human-generated assessments (labels) on existing [MLflow Traces](<../overview.md>). You can capture either `Feedback` or `Expectation` data, which can then be used to improve your agent through systematic evaluation. For more information on collecting assessments during app development, see [Label traces as a developer](<../dev_annotations/_index.md>).

Labeling sessions appear in the **Evaluations** tab of the MLflow UI. Because labeling sessions are logged as MLflow runs, you can also access the traces and associated assessments using the MLflow API [`mlflow.search_runs()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.search_runs).

Note

For new human-review workflows, Azure Databricks recommends [review queues](<../review_queues/_index.md>) (Beta), which combine question definition and reviewer assignment into a single focused workflow.

## Sections (read in order)

1. [How labeling sessions work](<01_How_labeling_sessions_work.md>)
2. [Create labeling sessions](<02_Create_labeling_sessions.md>)
3. [Manage labeling sessions](<03_Manage_labeling_sessions.md>)
4. [Add traces to sessions](<04_Add_traces_to_sessions.md>)
5. [Retrieve feedback responses](<05_Retrieve_feedback_responses.md>)
6. [Manage assigned users](<06_Manage_assigned_users.md>)
7. [Sync to evaluation datasets](<07_Sync_to_evaluation_datasets.md>)
8. [Best practices](<08_Best_practices.md>)
