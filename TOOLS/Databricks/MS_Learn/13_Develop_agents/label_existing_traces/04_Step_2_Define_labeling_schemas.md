---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/label_existing_traces/04_Step_2_Define_labeling_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable experts and collaborators to label traces - Step 2: Define labeling schemas

[← Step 1: Create an app with tracing](<03_Step_1_Create_an_app_with_tracing.md>) · [Step 4: Generate traces and add to the labeling session →](<05_Step_4_Generate_traces_and_add_to.md>) · section 4/8 of [Enable experts and collaborators to label traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Use the MLflow Review App to have domain experts review and label existing agent traces, collecting structured feedback and ground-truth expectations for evaluation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Labeling schemas define the questions and input types that domain experts will use to provide feedback on your traces. You can use MLflow's built-in schemas or create custom ones tailored to your specific evaluation criteria.

There are two main types of labeling schemas:

- **Expectation Type (`type="expectation"`)**: Used when the expert provides a "ground truth" or a correct answer. For example, providing the `expected_facts` for a RAG system's response. These labels can often be directly used in evaluation datasets.
- **Feedback Type (`type="feedback"`)**: Used for subjective assessments, ratings, or classifications. For example, rating a response on a scale of 1-5 for politeness, or classifying if a response met certain criteria.

See [Create and manage labeling schemas](<../labeling_schemas/_index.md>) to understand the various input methods for your schemas, such as categorical choices, numeric scales, or free-form text.

```python
from mlflow.genai.label_schemas import create_label_schema, InputCategorical, InputText

# Collect feedback on the summary
summary_quality = create_label_schema(
    name="summary_quality",
    type="feedback",
    title="Is this summary concise and helpful?",
    input=InputCategorical(options=["Yes", "No"]),
    instruction="Please provide a rationale below.",
    enable_comment=True,
    overwrite=True,
)

# Collect a ground truth summary
expected_summary = create_label_schema(
    name="expected_summary",
    type="expectation",
    title="Please provide the correct summary for the user's request.",
    input=InputText(),
    overwrite=True,
)
```

## Step 3: Create a labeling session

A labeling session is a special type of MLflow Run that organizes a set of traces for review by specific experts using selected labeling schemas. It acts as a queue for the review process.

See [Create and manage labeling sessions](<../labeling_sessions/_index.md>) for more details.

Here's how to create a labeling session:

```python
from mlflow.genai.labeling import create_labeling_session

# Create the labeling session with the schemas we created in the previous step
label_summaries = create_labeling_session(
    name="label_summaries",
    assigned_users=[],
    label_schemas=[summary_quality.name, expected_summary.name],
)
```
