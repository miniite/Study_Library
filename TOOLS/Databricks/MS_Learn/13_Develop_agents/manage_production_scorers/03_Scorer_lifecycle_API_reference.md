---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manage_production_scorers/03_Scorer_lifecycle_API_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage production scorers - Scorer lifecycle API reference

[← Manage scorers](<02_Manage_scorers.md>) · [overview ↑](<_index.md>) · section 3/3 of [Manage production scorers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Manage the lifecycle of production scorers in MLflow: list, update, stop, restart, and delete scorers used for GenAI quality monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Scorer instance methods

#### `Scorer.register()`

**API Reference:** [`Scorer.register`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer.register)

Register a custom scorer function with the server. Used for scorers created with the [`@scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.scorer) decorator.

```python
@scorer
def custom_scorer(outputs):
    return len(str(outputs.get("response", "")))

# Register the custom scorer
my_scorer = custom_scorer.register(name="response_length")
```

**Parameters:**

- `name` (str): Unique name for the scorer within the experiment. Defaults to the existing name of the scorer.

**Returns:** New [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer) instance with server registration

#### `Scorer.start()`

**API Reference:** [`Scorer.start`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer.start)

Begin online evaluation with the specified sampling configuration.

```python
from mlflow.genai.scorers import ScorerSamplingConfig

# Start monitoring with sampling
active_scorer = registered_scorer.start(
    sampling_config=ScorerSamplingConfig(
        sample_rate=0.5,
        filter_string="trace.status = 'OK'"
    ),
)
```

**Parameters:**

- `name` (str): Name of the scorer. If not provided, defaults to the current name of the scorer.
- `sampling_config` ([`ScorerSamplingConfig`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ScorerSamplingConfig)): Trace sampling configuration
  - `sample_rate` (float): Fraction of traces to evaluate (0.0-1.0). Default: 1.0
  - `filter_string` (str, optional): MLflow-compatible filter for trace selection

**Returns:** New [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer) instance in active state

#### `Scorer.update()`

**API Reference:** [`Scorer.update`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer.update)

Modify the sampling configuration of an active scorer. This is an immutable operation.

```python
# Update sampling rate (returns new scorer instance)
updated_scorer = active_scorer.update(
    sampling_config=ScorerSamplingConfig(
        sample_rate=0.8,
    ),
)

# Original scorer remains unchanged
print(f"Original: {active_scorer.sample_rate}")  # 0.5
print(f"Updated: {updated_scorer.sample_rate}")   # 0.8
```

**Parameters:**

- `name` (str): Name of the scorer. If not provided, defaults to the current name of the scorer.
- `sampling_config` ([`ScorerSamplingConfig`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ScorerSamplingConfig)): Trace sampling configuration
  - `sample_rate` (float): Fraction of traces to evaluate (0.0-1.0). Default: 1.0
  - `filter_string` (str, optional): MLflow-compatible filter for trace selection

**Returns:** New [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer) instance with updated configuration

#### `Scorer.stop()`

**API Reference:** [`Scorer.stop`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer.stop)

Stop online evaluation by setting sample rate to 0. Keeps the scorer registered.

```python
# Stop monitoring but keep scorer registered
stopped_scorer = active_scorer.stop()
print(f"Sample rate: {stopped_scorer.sample_rate}")  # 0
```

**Parameters:**

- `name` (str): Name of the scorer. If not provided, defaults to the current name of the scorer.

**Returns:** New [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer) instance with sample\_rate=0

### Scorer registry functions

#### `mlflow.genai.scorers.get_scorer()`

**API Reference:** [`get_scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.get_scorer)

Retrieve a registered scorer by name.

```python
from mlflow.genai.scorers import get_scorer

# Get existing scorer by name
existing_scorer = get_scorer(name="safety_monitor")
print(f"Current sample rate: {existing_scorer.sample_rate}")
```

**Parameters:**

- `name` (str): Name of the registered scorer

**Returns:** [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer) instance

#### `mlflow.genai.scorers.list_scorers()`

**API Reference:** [`list_scorers`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.list_scorers)

List all registered scorers for the current experiment.

```python
from mlflow.genai.scorers import list_scorers

# List all registered scorers
all_scorers = list_scorers()
for scorer in all_scorers:
    print(f"Name: {scorer._server_name}")
    print(f"Sample rate: {scorer.sample_rate}")
    print(f"Filter: {scorer.filter_string}")
```

**Returns:** List of [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer) instances

#### `mlflow.genai.scorers.delete_scorer()`

**API Reference:** [`delete_scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.delete_scorer)

Delete a registered scorer by name.

```python
from mlflow.genai.scorers import delete_scorer

# Delete existing scorer by name
delete_scorer(name="safety_monitor")
```

**Parameters:**

- `name` (str): Name of the registered scorer

**Returns:** None

### Scorer properties

#### `Scorer.sample_rate`

Current sampling rate (0.0-1.0). Returns 0 for stopped scorers.

```python
print(f"Sampling {scorer.sample_rate * 100}% of traces")
```

#### `Scorer.filter_string`

Current trace filter string for MLflow trace selection.

```python
print(f"Filter: {scorer.filter_string}")
```

### Configuration classes

#### `ScorerSamplingConfig`

**API Reference:** [`ScorerSamplingConfig`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.ScorerSamplingConfig)

Data class that holds sampling configuration for a scorer.

```python
from mlflow.genai.scorers import ScorerSamplingConfig

config = ScorerSamplingConfig(
    sample_rate=0.5,
    filter_string="trace.status = 'OK'"
)
```

**Attributes:**

- `sample_rate` (float, optional): Sampling rate between 0.0 and 1.0
- `filter_string` (str, optional): MLflow trace filter

### Metric backfill

#### `backfill_scorers()`

```python
from databricks.agents.scorers import backfill_scorers, BackfillScorerConfig

job_id = backfill_scorers(
    experiment_id="your-experiment-id",
    scorers=[
        BackfillScorerConfig(scorer=safety_scorer, sample_rate=0.8),
        BackfillScorerConfig(scorer=response_length, sample_rate=0.9)
    ],
    start_time=datetime(2024, 1, 1),
    end_time=datetime(2024, 1, 31)
)
```

**Parameters:**

All parameters are keyword-only.

- **`experiment_id`** *(str, optional)*: The ID of the experiment to backfill. If not provided, uses the current experiment context
- **`scorers`** *(Union[List[BackfillScorerConfig], List[str]], required)*: List of `BackfillScorerConfig` objects with custom sample rates (if sample\_rate is not provided in BackfillScorerConfig, defaults to the registered scorer's sample rate), OR list of scorer names (strings) to use current sample rates from the experiment's scheduled scorers. Cannot be empty.
- **`start_time`** *(datetime, optional)*: Start time for backfill evaluation. If you omit this but pass `end_time`, the backfill starts one day before `end_time`
- **`end_time`** *(datetime, optional)*: End time for backfill evaluation. If you omit this but pass `start_time`, the backfill runs through the current time

Important

If you omit both `start_time` and `end_time`, the backfill covers only the last seven days, not the full trace history. Omitting only one bound applies a different default, as described above. To evaluate older traces, pass an explicit `start_time`.

**Returns:** Job ID of the created backfill job for status tracking (str)

**Next step:** [Agent observability recipes](<../recipes.md>)
