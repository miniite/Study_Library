---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_schemas/01_How_labeling_schemas_work_Labeling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling schemas - How labeling schemas work + Labeling schemas for built-in LLM judges

[← overview](<_index.md>) · [Create custom labeling schemas →](<02_Create_custom_labeling_schemas.md>) · section 1/5 of [Create and manage labeling schemas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Labeling schemas define the questions domain experts answer in the MLflow Review App, giving you structured, consistent feedback for evaluating your agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-schemas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## How labeling schemas work

When you create a labeling session, you associate it with one or more labeling schemas. Each schema represents an assessment that is attached to a trace. Assessments are either `Feedback` or `Expectation`. For details, see [Label traces as a developer](<../dev_annotations/_index.md>).

The schemas control:

- The question shown to reviewers.
- The input method (for example, drop-down menu or text box).
- Validation rules and constraints.
- Optional instructions and comments.

MLflow provides predefined schema names for the [built-in LLM Judges](<../scorers.md>) that use expectations. You can create custom schemas using these names to ensure compatibility with the built-in evaluation functionality.

The following table shows the predefined labeling schemas and their usage.

| Schema name | Usage | Used by these built-in judges |
| --- | --- | --- |
| `GUIDELINES` | Collects ideal instructions the agent should follow for a request. | [`ExpectationGuidelines`](<../guidelines/_index.md>) |
| `EXPECTED_FACTS` | Collects factual statements that must be included for correctness. | [`Correctness`](<../judges.md>), [`RetrievalSufficiency`](<../judges.md>) |
| `EXPECTED_RESPONSE` | Collects the complete ground-truth answer. | [`Correctness`](<../judges.md>), [`RetrievalSufficiency`](<../judges.md>) |

### Examples of labeling schemas for built-in LLM judges

For details, see the [API reference](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.label_schemas.create_label_schema).

```python
import mlflow.genai.label_schemas as schemas
from mlflow.genai.label_schemas import LabelSchemaType, InputTextList, InputText

# Schema for collecting expected facts
expected_facts_schema = schemas.create_label_schema(
    name=schemas.EXPECTED_FACTS,
    type=LabelSchemaType.EXPECTATION,
    title="Expected facts",
    input=InputTextList(max_length_each=1000),
    instruction="Please provide a list of facts that you expect to see in a correct response.",
    overwrite=True
)

# Schema for collecting guidelines
guidelines_schema = schemas.create_label_schema(
    name=schemas.GUIDELINES,
    type=LabelSchemaType.EXPECTATION,
    title="Guidelines",
    input=InputTextList(max_length_each=500),
    instruction="Please provide guidelines that the model's output is expected to adhere to.",
    overwrite=True
)

# Schema for collecting expected response
expected_response_schema = schemas.create_label_schema(
    name=schemas.EXPECTED_RESPONSE,
    type=LabelSchemaType.EXPECTATION,
    title="Expected response",
    input=InputText(),
    instruction="Please provide a correct agent response.",
    overwrite=True
)
```
