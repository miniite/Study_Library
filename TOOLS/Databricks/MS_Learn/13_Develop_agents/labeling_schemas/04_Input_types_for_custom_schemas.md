---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_schemas/04_Input_types_for_custom_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling schemas - Input types for custom schemas

[← Manage labeling schemas](<03_Manage_labeling_schemas.md>) · [Complete examples →](<05_Complete_examples.md>) · section 4/5 of [Create and manage labeling schemas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Labeling schemas define the questions domain experts answer in the MLflow Review App, giving you structured, consistent feedback for evaluating your agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow supports the input types shown in the table for collecting different kinds of feedback. The following sections show examples for each type.

| Input type | Description and usage |
| --- | --- |
| `InputCategorical` | A single-select drop-down menu. Use for mutually exclusive options, such as ratings or classifications. |
| `InputCategoricalList` | A multi-select drop-down menu. Use when multiple options can be selected. |
| `InputText` | A free-form text box. Use when the response is open-ended, such as detailed explanations or custom feedback. |
| `InputTextList` | Multiple free-form text boxes. Use for lists of text items, such as facts or requirements. |
| `InputNumeric` | A numeric range. Use for numerical ratings or scores. |

### `InputCategorical`

```python
from mlflow.genai.label_schemas import InputCategorical

# Rating scale
rating_input = InputCategorical(
    options=["1 - Poor", "2 - Below Average", "3 - Average", "4 - Good", "5 - Excellent"]
)

# Binary choice
safety_input = InputCategorical(options=["Safe", "Unsafe"])

# Multiple categories
error_type_input = InputCategorical(
    options=["Factual Error", "Logical Error", "Formatting Error", "No Error"]
)
```

### `InputCategoricalList`

```python
from mlflow.genai.label_schemas import InputCategoricalList

# Multiple error types can be present
errors_input = InputCategoricalList(
    options=[
        "Factual inaccuracy",
        "Missing context",
        "Inappropriate tone",
        "Formatting issues",
        "Off-topic content"
    ]
)

# Multiple content types
content_input = InputCategoricalList(
    options=["Technical details", "Examples", "References", "Code samples"]
)
```

### `InputText`

```python
from mlflow.genai.label_schemas import InputText

# General feedback
feedback_input = InputText(max_length=500)

# Specific improvement suggestions
improvement_input = InputText(
    max_length=200  # Limit length for focused feedback
)

# Short answers
summary_input = InputText(max_length=100)
```

### `InputTextList`

```python
from mlflow.genai.label_schemas import InputTextList

# List of factual errors
errors_input = InputTextList(
    max_count=10,        # Maximum 10 errors
    max_length_each=150  # Each error description limited to 150 chars
)

# Missing information
missing_input = InputTextList(
    max_count=5,
    max_length_each=200
)

# Improvement suggestions
suggestions_input = InputTextList(max_count=3)  # No length limit per item
```

### `InputNumeric`

```python
from mlflow.genai.label_schemas import InputNumeric

# Confidence score
confidence_input = InputNumeric(
    min_value=0.0,
    max_value=1.0
)

# Rating scale
rating_input = InputNumeric(
    min_value=1,
    max_value=10
)

# Cost estimate
cost_input = InputNumeric(min_value=0)  # No maximum limit
```
