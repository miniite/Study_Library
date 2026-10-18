---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/instructor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/instructor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tracing Instructor

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/instructor)

<!-- explainer:start -->
> **From Microsoft Learn** - Tracing Instructor
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/instructor](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/instructor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![Instructor Tracing using autolog](<../_media/instructor_tracing_f45629_7ed4c0.png>)

[Instructor](https://python.useinstructor.com/) is an open-source Python library built on top of Pydantic, simplifying structured LLM outputs with validation, retries, and streaming.

[MLflow Tracing](<overview.md>) works with Instructor by enabling auto-tracing for the underlying LLM libraries. For example, if you use Instructor for OpenAI LLMs, you can enable tracing with [`mlflow.openai.autolog()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.openai.html#mlflow.openai.autolog) and the generated traces will capture the structured outputs from Instructor.

Similarly, you can also trace Instructor with other LLM providers, such as Anthropic, Gemini, and LiteLLM, by enabling the corresponding autologging in MLflow.

Note

On serverless compute clusters, autologging is not automatically enabled. You must explicitly call the appropriate autolog function (for example `mlflow.openai.autolog()` or`mlflow.anthropic.autolog()`) to enable automatic tracing for this integration.

Note

The example below requires MLflow 3.14 or later because it stores traces in Unity Catalog.

### Example Usage

The following example shows how to trace Instructor call that wraps an OpenAI API.

```python
import instructor
from pydantic import BaseModel
from openai import OpenAI
import mlflow
from mlflow.entities.trace_location import UnityCatalog

# Use other autologging function e.g., mlflow.anthropic.autolog() if you are using Instructor with different LLM providers
mlflow.openai.autolog()

# Set up MLflow tracking on Databricks
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/instructor-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)

# Use Instructor as usual
class ExtractUser(BaseModel):
    name: str
    age: int

client = instructor.from_openai(OpenAI())

res = client.chat.completions.create(
    model="gpt-4o-mini",
    response_model=ExtractUser,
    messages=[{"role": "user", "content": "John Doe is 30 years old."}],
)
print(f"Name: {res.name}, Age:{res.age}")
```

## Additional resources

- [Understand tracing concepts](<overview.md>) - Learn how MLflow captures and organizes trace data
- [Debug and observe your app](<observe_with_traces.md>) - Use the Trace UI to analyze your Instructor application's behavior
- [Evaluate your app's quality](<evaluate_app/_index.md>) - Set up quality assessment for your structured output application
