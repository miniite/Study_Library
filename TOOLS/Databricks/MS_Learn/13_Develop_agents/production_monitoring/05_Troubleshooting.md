---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/production_monitoring/05_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up production monitoring - Troubleshooting

[← Best practices](<04_Best_practices.md>) · [overview ↑](<_index.md>) · section 5/5 of [Set up production monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Set up automated quality monitoring in MLflow by scheduling scorers to run on a sample of production GenAI traces for continuous quality assessment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Scorers not running

If scorers aren't executing, check the following:

1. **Check experiment**: Ensure that traces are logged to the experiment, not to individual runs.
2. **Sampling rate**: With low sample rates, it might take time to see results.
3. **Verify filter string**: Ensure your `filter_string` matches actual traces.

### Serialization issues

Custom scorers for production monitoring are serialized so they can be executed remotely by the monitoring service. This imposes several constraints:

- **Notebook requirement**: Custom `@scorer` functions must be defined and registered from a Databricks notebook. The serialization mechanism relies on the notebook environment.
- **Self-contained functions**: All imports must be inline within the function body. References to external variables, modules, or objects defined outside the function are not captured during serialization.
- **No class-based scorers**: Only `@scorer` decorator-based scorers can be registered. Class-based `Scorer` subclasses cannot be serialized for remote execution.
- **No type hints requiring imports**: Type hints in the function signature that require import statements (for example, `List` from `typing`) cause serialization failures.

When you create a custom scorer, include imports in the function definition.

```python
# Avoid external dependencies
import external_library  # Outside function

@scorer
def bad_scorer(outputs):
    return external_library.process(outputs)

# Include imports in the function definition
@scorer
def good_scorer(outputs):
    import json  # Inside function
    return len(json.dumps(outputs))

# Avoid using type hints in scorer function signature that requires imports
from typing import List

@scorer
def scorer_with_bad_types(outputs: List[str]):
    return False

# Class-based scorers are not supported for production monitoring
class MyScorer(Scorer):
    name: str = "my_scorer"
    def __call__(self, outputs):
        return len(outputs) > 10
```

**Next step:** [Manage production scorers](<../manage_production_scorers/_index.md>)

## Additional resources

- [Backfill historical traces with scorers](<../backfill_scorers.md>) - Retroactively apply scorers to historical traces.
- [Code-based scorers](<../custom_scorers.md>) - Build scorers tailored to your needs.
- [Evaluate conversations](<../evaluate_conversations/_index.md>) - Learn about multi-turn conversation evaluation and multi-turn judges.
- [Building MLflow evaluation datasets](<../build_eval_dataset/_index.md>) - Use monitoring results to improve quality.

## Reference guides

- [Manage production scorers](<../manage_production_scorers/_index.md>) - API reference for scorer lifecycle management.
- [Scorers and LLM judges](<../scorers.md>) - Understand the metrics that power monitoring.
- [Evaluate your agent](<../eval_harness/_index.md>) - How offline evaluation relates to production.
