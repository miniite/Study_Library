---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_sessions/02_Create_labeling_sessions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling sessions - Create labeling sessions

[← How labeling sessions work](<01_How_labeling_sessions_work.md>) · [Manage labeling sessions →](<03_Manage_labeling_sessions.md>) · section 2/8 of [Create and manage labeling sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - MLflow labeling sessions organize a set of traces for domain experts to review in the Review App, so you can collect expert feedback and curate evaluation datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create labeling sessions using the UI or the API.

Important

Session names might not be unique. Use the MLflow run ID (`session.mlflow_run_id`) to store and reference sessions.

### Create sessions using the UI

To create a labeling session in the MLflow UI:

1. In the Databricks workspace, in the left sidebar, click **Experiments**.
2. Click the name of your experiment to open it.
3. Click **Labeling sessions** in the sidebar.
4. Click **Create session**. The **Create Labeling Session** dialog appears.

   ![MLflow create labeling session form](<../../_media/create_labeling_session_form_99678b_867a18.png>)
5. Enter a name for the session.

   You can also optionally specify an evaluation dataset or select labeling schemas.

   The **Label preview** section lets you view how the questions appear for reviewers.
6. When you are ready, click **Create Session**. The new session appears in the list on the left side of the page.
7. To share the session with reviewers, click the session name in the list, and then click **Share** at the upper right.

   ![MLflow share labeling session](<../../_media/share_button_50cc95_ae1ee7.png>)
8. Enter an email address for each reviewer and click **Save**. Reviewers are notified and given access to the review app.

### View sessions using the UI

To view reviewer feedback for a session, click the session name in the list, then click the request.

![View reviewer feedback.](<../../_media/reviewer_feedback_3bfc1d_6d4b8d.png>)

A notification appears showing the trace and reviewer assessments. To display reviewers' input, click **Assessments** at the upper right.

![View reviewer assessments.](<../../_media/reviewer_assessments_c6e7d2_191a0b.png>)

### Create sessions using the API

To create sessions with full programmatic control over all configuration options, use the MLflow API [`mlflow.genai.labeling.create_labeling_session()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.create_labeling_session).

#### Create a basic session

```python
import mlflow.genai.labeling as labeling
import mlflow.genai.label_schemas as schemas

# Create a simple labeling session with built-in schemas
session = labeling.create_labeling_session(
    name="customer_service_review_jan_2024",
    assigned_users=["alice@company.com", "bob@company.com"],
    label_schemas=[schemas.EXPECTED_FACTS]  # Required: at least one schema needed
)

print(f"Created session: {session.name}")
print(f"Session ID: {session.labeling_session_id}")
```

#### Create a session using custom label schemas

```python
import mlflow.genai.labeling as labeling
import mlflow.genai.label_schemas as schemas

# Create custom schemas first
quality_schema = schemas.create_label_schema(
    name="response_quality",
    type="feedback",
    title="Rate the response quality",
    input=schemas.InputCategorical(options=["Poor", "Fair", "Good", "Excellent"]),
    overwrite=True,
)

# Create session using the schemas
session = labeling.create_labeling_session(
    name="quality_assessment_session",
    assigned_users=["expert@company.com"],
    label_schemas=["response_quality", schemas.EXPECTED_FACTS],
)
```
