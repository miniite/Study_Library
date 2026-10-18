---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/review_queues/03_Manage_review_queues_with_the_SDK"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Collect structured human feedback with review queues - Manage review queues with the SDK

[← Flag items for review](<02_Flag_items_for_review.md>) · [Permissions →](<04_Permissions.md>) · section 3/4 of [Collect structured human feedback with review queues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use MLflow review queues to route AI traces and dataset records to human reviewers who answer structured questions one item at a time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/review-queues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can manage review queues from Python with the `mlflow.genai.databricks.review_queues` module instead of the UI, for example to route traces to reviewers as part of an automated pipeline.

Note

These APIs run against an Azure Databricks workspace and require MLflow 3.17.1 or later.

Install the required version:

```bash
pip install "mlflow>=3.17.1"
```

To assign traces to a reviewer, create their personal queue (or get the existing one), then add traces to it. Each reviewer has one personal queue that holds their assigned items and uses every question in the experiment:

```python
import mlflow
from mlflow.genai.databricks import review_queues as rq

mlflow.set_tracking_uri("databricks")
experiment_id = "<your-experiment-id>"

# Create (or get) a reviewer's personal queue, then add traces to it.
queue = rq.create_review_queue(experiment_id, "reviewer@example.com", queue_type="USER")
rq.add_review_queue_items(experiment_id, queue.queue_id, trace_ids=["<trace-id>"])
```

To set up a shared queue that asks its own questions, create the questions, create a `CUSTOM` queue that pins them, and assign reviewers:

```python
question = rq.create_review_question(
    experiment_id,
    title="Is the response factually correct?",
    type="FEEDBACK",
    input=rq.InputCategorical(options=["yes", "no"]),
)
queue = rq.create_review_queue(
    experiment_id, "Factual accuracy", question_ids=[question.question_id]
)
rq.add_review_queue_member(experiment_id, queue.queue_id, "reviewer@example.com")
rq.add_review_queue_items(experiment_id, queue.queue_id, trace_ids=["<trace-id>"])
```

For the full set of operations and their parameters, see the [API reference](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#module-mlflow.genai.databricks.review_queues).
