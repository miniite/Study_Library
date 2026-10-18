---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/label_existing_traces/07_Step_6_View_and_use_collected_labe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable experts and collaborators to label traces - Step 6: View and use collected labels

[← Step 5: Share the Review App with experts](<06_Step_5_Share_the_Review_App_with_e.md>) · [Review App content rendering →](<08_Review_App_content_rendering.md>) · section 7/8 of [Enable experts and collaborators to label traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Use the MLflow Review App to have domain experts review and label existing agent traces, collecting structured feedback and ground-truth expectations for evaluation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your domain experts have completed their reviews, the collected feedback is attached to the traces within the labeling session. You can retrieve these labels programmatically to analyze them or use them to create evaluation datasets.

Labels are stored as [`Assessment`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Assessment) objects on each [`Trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Trace) within the labeling session.

### Use the MLflow UI

To review the results, go to the MLflow experiment.



### Use the MLflow SDK

The following code fetches all traces from the labeling session's run and extracts the assessments (labels) into a pandas DataFrame for easier analysis.

```python
labeled_traces_df = mlflow.search_traces(run_id=label_summaries.mlflow_run_id)
```
