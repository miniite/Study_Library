---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_schemas/02_Create_custom_labeling_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling schemas - Create custom labeling schemas

[← How labeling schemas work + Labeling schemas for built-in LLM judges](<01_How_labeling_schemas_work_Labeling.md>) · [Manage labeling schemas →](<03_Manage_labeling_schemas.md>) · section 2/5 of [Create and manage labeling schemas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Labeling schemas define the questions domain experts answer in the MLflow Review App, giving you structured, consistent feedback for evaluating your agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For more control over the feedback you collect, create a custom labeling schema using the MLflow UI or API.

Schemas are scoped to experiments, so schema names must be unique within your MLflow experiment.

Schemas are one of two types:

- `feedback`: Subjective assessments like ratings, preferences, or opinions.
- `expectation`: Objective ground truth like correct answers or expected behavior.

For details, see [Label traces as a developer](<../dev_annotations/_index.md>). For parameter definitions, see the [API reference](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.create_label_schema).

### Create custom schemas using the UI

To create a custom schema in the MLflow UI:

1. In the Databricks workspace, in the left sidebar, click **Experiments**.
2. Click the name of your experiment to open it.
3. Click **Labeling schemas** in the sidebar.
4. If an existing labeling schema appears, you can edit it. To create or add a new labeling schema, click **Add Label Schema**, and edit the fields.

   ![MLflow experiment UI form](<../../_media/labeling_schemas_form_823929_9e6b96.png>)

   When you select the **Input type**, the fields below it change to let you specify detailed requirements, such as length limits for text, options for categorical choices, or a numeric range.

   As you enter information in the fields, the box at the right updates to reflect the schema you're creating.
5. When you are done, click **Save**.

The following video shows the process.



### Create custom schemas using the API

You can create schemas using [`mlflow.genai.label_schemas.create_label_schema()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.create_label_schema). All schemas require a name, type, title, and input specification.

#### Basic schema example

```python
import mlflow.genai.label_schemas as schemas
from mlflow.genai.label_schemas import InputCategorical, InputText

# Create a feedback schema for rating response quality
quality_schema = schemas.create_label_schema(
    name="response_quality",
    type="feedback",
    title="How would you rate the overall quality of this response?",
    input=InputCategorical(options=["Poor", "Fair", "Good", "Excellent"]),
    instruction="Consider accuracy, relevance, and helpfulness when rating."
)
```

#### Custom schema feedback example

```python
import mlflow.genai.label_schemas as schemas
from mlflow.genai.label_schemas import InputCategorical, InputTextList

# Feedback schema for subjective assessment
tone_schema = schemas.create_label_schema(
    name="response_tone",
    type="feedback",
    title="Is the response tone appropriate for the context?",
    input=InputCategorical(options=["Too formal", "Just right", "Too casual"]),
    enable_comment=True  # Allow additional comments
)
```

#### Custom schema expectation example

```python
# Expectation schema for ground truth
facts_schema = schemas.create_label_schema(
    name="required_facts",
    type="expectation",
    title="What facts must be included in a correct response?",
    input=InputTextList(max_count=5, max_length_each=200),
    instruction="List key facts that any correct response must contain."
)
```
