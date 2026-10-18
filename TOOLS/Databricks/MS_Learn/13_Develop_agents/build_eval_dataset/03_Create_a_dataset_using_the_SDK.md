---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/build_eval_dataset/03_Create_a_dataset_using_the_SDK"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Building MLflow evaluation datasets - Create a dataset using the SDK

[← Create a dataset using the UI](<02_Create_a_dataset_using_the_UI.md>) · [Update existing datasets →](<04_Update_existing_datasets.md>) · section 3/4 of [Building MLflow evaluation datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Build MLflow evaluation datasets for your agents using various methods, including from traces, from scratch, from existing data, or synthetic generation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/build-eval-dataset); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to use the SDK to create a dataset. For reference information, see [Evaluation dataset reference](<../eval_datasets/_index.md>).

### Step 1. Create the dataset

```python
import mlflow
import mlflow.genai.datasets
import time
from databricks.connect import DatabricksSession

# 0. If you are using a local development environment, connect to Serverless Spark which powers MLflow's evaluation dataset service
spark = DatabricksSession.builder.remote(serverless=True).getOrCreate()

# 1. Create an evaluation dataset

# Replace with a Unity Catalog schema where you have CREATE TABLE permission
uc_schema = "workspace.default"
# This table will be created in the above UC schema
evaluation_dataset_table_name = "email_generation_eval"

eval_dataset = mlflow.genai.datasets.create_dataset(
    name=f"{uc_schema}.{evaluation_dataset_table_name}",
)
print(f"Created evaluation dataset: {uc_schema}.{evaluation_dataset_table_name}")
```

### Step 2: Add records to your dataset

This section describes several options for adding records to the evaluation dataset.

#### From existing traces

One of the most effective ways to build a relevant evaluation dataset is by curating examples directly from your application's historical interactions captured by MLflow Tracing. You can create datasets from traces using either the MLflow Monitoring UI or the SDK.

Programmatically search for traces and then add them to the dataset using `search_traces()`. Use filters to identify traces by success, failure, use in production, or other properties. See [Programmatic access to traces](<../query_via_sdk/_index.md>).

```python
import mlflow

# 2. Search for traces
traces = mlflow.search_traces(
    filter_string="attributes.status = 'OK' AND tags.environment = 'production'",
    order_by=["attributes.timestamp_ms DESC"],
    max_results=10
)

print(f"Found {len(traces)} successful traces")

# 3. Add the traces to the evaluation dataset
eval_dataset = eval_dataset.merge_records(traces)
print(f"Added {len(traces)} records to evaluation dataset")

# Preview the dataset
df = eval_dataset.to_df()
print(f"\nDataset preview:")
print(f"Total records: {len(df)}")
print("\nSample record:")
sample = df.iloc[0]
print(f"Inputs: {sample['inputs']}")
```

#### Select traces for evaluation datasets

Before adding traces to your dataset, identify which traces represent important test cases for your evaluation needs. You can use both quantitative and qualitative analysis to select representative traces.

**Quantitative trace selection**

Use the MLflow UI or SDK to filter and analyze traces based on measurable characteristics:

- **In the MLflow UI**: Filter by tags (e.g., `tag.quality_score < 0.7`), search for specific inputs/outputs, sort by latency or token usage
- **Programmatically**: Query traces to perform advanced analysis

```python
import mlflow
import pandas as pd

# Search for traces with potential quality issues
traces_df = mlflow.search_traces(
    filter_string="tag.quality_score < 0.7",
    max_results=100
)

# Analyze patterns
# For example, check if quality issues correlate with token usage
correlation = traces_df["span.attributes.usage.total_tokens"].corr(traces_df["tag.quality_score"])
print(f"Correlation between token usage and quality: {correlation}")
```

For complete trace query syntax and examples, see [Programmatic access to traces](<../query_via_sdk/_index.md>).

**Qualitative trace selection**

Review individual traces to identify patterns requiring human judgment:

- Examine inputs that led to low-quality outputs
- Look for patterns in how your application handled edge cases
- Identify missing context or faulty reasoning
- Compare high-quality vs. low-quality traces to understand differentiating factors

Once you've identified representative traces, add them to your dataset using the search and merge methods described above.

Tip

Enrich your traces with expected outputs or quality indicators to enable ground truth comparison. See [collect domain expert feedback](<../label_existing_traces/_index.md>) to add human labels.

#### From domain expert labels

Leverage feedback from domain experts captured in MLflow labeling sessions to enrich your evaluation datasets with ground truth labels. Before doing these steps, follow the [collect domain expert feedback](<../label_existing_traces/_index.md>) guide to create a labeling session.

Note

For new human-review workflows, Azure Databricks recommends [review queues](<../review_queues/_index.md>) (Beta). Reviewers curate expectations directly on dataset records, which land back in your evaluation dataset.

```python
import mlflow.genai.labeling as labeling

# Get a labeling sessions
all_sessions = labeling.get_labeling_sessions()
print(f"Found {len(all_sessions)} sessions")

for session in all_sessions:
    print(f"- {session.name} (ID: {session.labeling_session_id})")
    print(f"  Assigned users: {session.assigned_users}")

# Sync from the labeling session to the dataset

all_sessions[0].sync(dataset_name=f"{uc_schema}.{evaluation_dataset_table_name}")
```

Tip

After collecting expert feedback, you can align judges to match the human feedback. See [Align LLM judges with human feedback](<../align_judges/_index.md>).

#### Build from scratch or import existing

You can import an existing dataset or curate examples from scratch. Your data must match (or be transformed to match) the [evaluation dataset schema](<../eval_datasets/_index.md>).

```python
# Define comprehensive test cases
evaluation_examples = [
    {
        "inputs": {"question": "What is MLflow?"},
        "expected": {
            "expected_response": "MLflow is the largest open source AI engineering platform for agents, LLMs, and ML models.",
            "expected_facts": [
                "open source AI engineering platform",
                "agents, LLMs, and ML models",
                "experiment tracking",
                "model deployment"
            ]
        },
    },
]

eval_dataset = eval_dataset.merge_records(evaluation_examples)
```

#### Seed using synthetic data

Generating synthetic data can expand your testing efforts by quickly creating diverse inputs and covering edge cases. See [Synthesize evaluation sets](<../synthesize_evaluation_set/_index.md>).

#### For conversation simulation

To enable reproducible multi-turn testing, use code similar to the following to store test cases for conversation simulation. For complete documentation on simulating multi-turn conversations, see [Conversation simulation](<../conversation_simulation/_index.md>).

```python
from mlflow.genai.datasets import create_dataset, get_dataset
from mlflow.genai.simulators import ConversationSimulator

# Create a dataset for simulation test cases
dataset = create_dataset(
    name="conversation_scenarios",
    tags={"type": "simulation", "agent": "support-bot"},
)

# Define test cases with goals and personas
simulation_test_cases = [
    {
        "inputs": {
            "goal": "Get help setting up experiment tracking",
            "persona": "You are a data scientist new to MLflow",
        },
    },
    {
        "inputs": {
            "goal": "Debug a model deployment error",
            "persona": "You are a senior engineer who expects precise answers",
        },
    },
    {
        "inputs": {
            "goal": "Understand model versioning best practices",
            "persona": "You are building an ML platform for your team",
            "context": {"team_size": "large", "compliance": "strict"},
        },
    },
]

dataset.merge_records(simulation_test_cases)

# Later, use the dataset with ConversationSimulator
dataset = get_dataset(name="conversation_scenarios")
simulator = ConversationSimulator(test_cases=dataset)
```
