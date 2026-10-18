---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_sessions/07_Sync_to_evaluation_datasets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling sessions - Sync to evaluation datasets

[← Manage assigned users](<06_Manage_assigned_users.md>) · [Best practices →](<08_Best_practices.md>) · section 7/8 of [Create and manage labeling sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - MLflow labeling sessions organize a set of traces for domain experts to review in the Review App, so you can collect expert feedback and curate evaluation datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can synchronize collected `Expectations` to [Evaluation Datasets](<../build_eval_dataset/_index.md>).

### How dataset synchronization works

The `sync()` method performs an intelligent upsert operation. For API details, see [`mlflow.genai.LabelingSession.sync`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.LabelingSession.sync).

- Each trace's inputs serve as a unique key to identify records in the dataset.
- For traces with matching inputs, expectations from the labeling session overwrite existing expectations in the dataset when the expectation names are the same.
- Traces from the labeling session that do not match existing trace inputs in the dataset are added as new records.
- Existing dataset records with different inputs remain unchanged.

This approach allows you to iteratively improve your evaluation dataset by adding new examples and updating ground truth for existing examples.

### Dataset synchronization

```python
import mlflow.genai.labeling as labeling

# Find session with completed labels by name
all_sessions = labeling.get_labeling_sessions()
session = None
for s in all_sessions:
    if s.name == "completed_review_session":
        session = s
        break

if session:
    # Sync expectations to dataset
    session.sync(to_dataset="customer_service_eval_dataset")
    print("Synced expectations to evaluation dataset")
else:
    print("Session not found")
```
