---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manage_production_scorers/02_Manage_scorers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage production scorers - Manage scorers

[← Scorer lifecycle](<01_Scorer_lifecycle.md>) · [Scorer lifecycle API reference →](<03_Scorer_lifecycle_API_reference.md>) · section 2/3 of [Manage production scorers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Manage the lifecycle of production scorers in MLflow: list, update, stop, restart, and delete scorers used for GenAI quality monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following APIs are available to manage scorers.

| API | Description | Example |
| --- | --- | --- |
| [`list_scorers()`](<02_Manage_scorers.md#list-scorers>) | List all registered scorers for the current experiment. | [List scorers](#list) |
| [`get_scorer()`](<_index.md>) | Retrieve a registered scorer by name. | [`Scorer.update()`](#update) |
| [`Scorer.update()`](<_index.md>) | Modify the sampling configuration of an active scorer. This is an immutable operation. | [`Scorer.update()`](#update) |
| [`backfill_scorer()`](<_index.md>) | Retroactively apply new or updated metrics to historical traces. | [Backfill historical traces with scorers](<../backfill_scorers.md>) |
| [`delete_scorer()`](<_index.md>) | Delete a registered scorer by name. | [Stop and delete scorers](#delete) |

## List scorers

To view all registered scorers for your experiment:

```python
from mlflow.genai.scorers import list_scorers

# List all registered scorers
scorers = list_scorers()
for scorer in scorers:
    print(f"Name: {scorer.name}")
    print(f"Sample rate: {scorer.sample_rate}")
    print(f"Filter: {scorer.filter_string}")
    print("---")
```

## Get and update a scorer

Use `get_scorer()` to retrieve a scorer by name, then `update()` to modify its configuration. Because scorers are immutable, `update()` returns a new instance.

```python
from mlflow.genai.scorers import get_scorer, ScorerSamplingConfig

# Get existing scorer and update its configuration (immutable operation)
safety_judge = get_scorer(name="safety_monitor")
updated_judge = safety_judge.update(sampling_config=ScorerSamplingConfig(sample_rate=0.8))

# The original scorer remains unchanged; update() returns a new scorer instance
print(f"Original sample rate: {safety_judge.sample_rate}")  # Original rate
print(f"Updated sample rate: {updated_judge.sample_rate}")   # New rate
```

## Stop and delete scorers

Stopping a scorer sets its sample rate to 0 but keeps it registered. Deleting a scorer removes it from the server entirely.

```python
from mlflow.genai.scorers import get_scorer, delete_scorer, ScorerSamplingConfig

# Get existing scorer
databricks_scorer = get_scorer(name="databricks_mentions")

# Stop monitoring (sets sample_rate to 0, keeps scorer registered)
stopped_scorer = databricks_scorer.stop()
print(f"Sample rate after stop: {stopped_scorer.sample_rate}")  # 0

# Restart monitoring from a stopped scorer
restarted_scorer = stopped_scorer.start(sampling_config=ScorerSamplingConfig(sample_rate=0.5))

# Or remove scorer entirely from the server
delete_scorer(name=databricks_scorer.name)
```

## Immutable updates

Scorers, including LLM Judges, are immutable objects. When you update a scorer, an updated copy is created rather than modifying the original. This immutability helps ensure that scorers meant for production are not accidentally modified.

```python
from mlflow.genai.scorers import Safety, ScorerSamplingConfig

original_judge = Safety().register(name="safety")
original_judge = original_judge.start(
   sampling_config=ScorerSamplingConfig(sample_rate=0.3),
)

# Update returns new instance
updated_judge = original_judge.update(
    sampling_config=ScorerSamplingConfig(sample_rate=0.8),
)

# Original remains unchanged
print(f"Original: {original_judge.sample_rate}")  # 0.3
print(f"Updated: {updated_judge.sample_rate}")    # 0.8
```

## Best practices

- Check the scorer state before operations using `sample_rate`.
- Use the immutable pattern. Assign the results of `.start()`, `.update()`, `.stop()` to variables.
- Understand the difference between `.stop()` (preserves registration) and `delete_scorer()` (removes entirely).
