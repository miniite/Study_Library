---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/align_judges/02_Step_1_Set_up_the_judge_and_genera"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Align LLM judges with human feedback - Step 1: Set up the judge and generate traces

[← Requirements](<01_Requirements.md>) · [Step 2: Collect human feedback →](<03_Step_2_Collect_human_feedback.md>) · section 2/6 of [Align LLM judges with human feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Align MLflow LLM judges with human evaluation standards to create domain-specific evaluators.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/align-judges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set up your initial judge and generate traces with assessments. You can achieve reasonable alignment with at least 10 traces, but 50-100 traces yield better results.

### Built-in judge

Instantiate a built-in judge directly. Built-in judges expose a `name` attribute (the default is a snake\_case string such as `relevance_to_query`) that you'll use when logging human feedback in Step 2.

```python
from mlflow.genai.scorers import RelevanceToQuery
import mlflow
from mlflow.entities.trace_location import UnityCatalog

# Create or set an MLflow experiment for alignment.
# Use a workspace path such as /Shared/<name> or /Users/<your-email>/<name>.
experiment = mlflow.set_experiment(
    experiment_name="/Shared/relevance-alignment",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)
experiment_id = experiment.experiment_id

# Use a built-in judge
initial_judge = RelevanceToQuery()
```

### Custom judge

Create a custom judge with [`make_judge()`](<../custom_judge.md>). The `name` argument is the same name you'll use when logging human feedback in Step 2.

```python
from mlflow.genai.judges import make_judge
import mlflow
from mlflow.entities.trace_location import UnityCatalog

# Create or set an MLflow experiment for alignment.
# Use a workspace path such as /Shared/<name> or /Users/<your-email>/<name>.
experiment = mlflow.set_experiment(
    experiment_name="/Shared/product-quality-alignment",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)
experiment_id = experiment.experiment_id

# Create initial judge with template-based evaluation
initial_judge = make_judge(
    name="product_quality",
    instructions=(
        "Evaluate if the product description in {{ outputs }} "
        "is accurate and helpful for the query in {{ inputs }}. "
        "Rate as: excellent, good, fair, or poor"
    ),
    model="databricks:/databricks-gpt-oss-120b",
)
```

Define your application logic. The following example uses a [Databricks-hosted foundation model](<../../12_Unity_Gateway/supported_models/_index.md>) to generate a product description from a query. Replace this with your own application code:

```python
import mlflow
from databricks_openai import DatabricksOpenAI

# Enable automatic tracing of OpenAI calls
mlflow.openai.autolog()

# Create an OpenAI client connected to Databricks-hosted LLMs
client = DatabricksOpenAI()
model_name = "databricks-claude-sonnet-4-6"

def generate_product_description(query: str) -> str:
    response = client.chat.completions.create(
        model=model_name,
        messages=[
            {
                "role": "system",
                "content": "You write concise, accurate product descriptions.",
            },
            {"role": "user", "content": query},
        ],
    )
    return response.choices[0].message.content
```

Generate traces and run the judge. Use the judge's `name` attribute (for example, `relevance_to_query` for the built-in judge above, or `product_quality` for the custom judge above) as the feedback `name`:

```python
# Generate traces for alignment (minimum 10, recommended 50+)
for i in range(50):
    query = f"Tell me about product {i}"
    description = generate_product_description(query)

    # Retrieve the ID of the most recent finished trace
    trace_id = mlflow.get_last_active_trace_id()
    trace = mlflow.get_trace(trace_id)

    # Generate judge assessment
    judge_result = initial_judge(trace=trace)

    # Log judge feedback to the trace using the judge's name
    mlflow.log_feedback(
        trace_id=trace_id,
        name=initial_judge.name,
        value=judge_result.value,
        rationale=judge_result.rationale,
    )
```
