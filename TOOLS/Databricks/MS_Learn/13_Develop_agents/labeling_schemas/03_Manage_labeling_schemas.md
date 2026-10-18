---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_schemas/03_Manage_labeling_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling schemas - Manage labeling schemas

[← Create custom labeling schemas](<02_Create_custom_labeling_schemas.md>) · [Input types for custom schemas →](<04_Input_types_for_custom_schemas.md>) · section 3/5 of [Create and manage labeling schemas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Labeling schemas define the questions domain experts answer in the MLflow Review App, giving you structured, consistent feedback for evaluating your agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using the API, you can list, update, and delete labeling schemas.

### List schemas

To get information about an existing schema, use the API `get_label_schema`. You must provide the name of the schema. as shown in the following example. For details, see the API reference: [`get_label_schema`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.get_label_schema).

```python
import mlflow.genai.label_schemas as schemas

# Get an existing schema
schema = schemas.get_label_schema("response_quality")
print(f"Schema: {schema.name}")
print(f"Type: {schema.type}")
print(f"Title: {schema.title}")
```

### Update schemas

To update an existing schema, use the API `create_label_schema` and set the `overwrite` parameter to `True`. For details, see the API reference: [`create_label_schema`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.create_label_schema).

```python
import mlflow.genai.label_schemas as schemas
from mlflow.genai.label_schemas import InputCategorical

# Update by recreating with overwrite=True
updated_schema = schemas.create_label_schema(
    name="response_quality",
    type="feedback",
    title="Rate the response quality (updated question)",
    input=InputCategorical(options=["Excellent", "Good", "Fair", "Poor", "Very Poor"]),
    instruction="Updated: Focus on factual accuracy above all else.",
    overwrite=True  # Replace existing schema
)
```

### Delete schemas

The following example shows how to delete a labeling schema. For details, see the API reference: [`delete_label_schema`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.delete_label_schema).

```python
import mlflow.genai.label_schemas as schemas

# Remove a schema that's no longer needed
schemas.delete_label_schema("old_schema_name")
```
