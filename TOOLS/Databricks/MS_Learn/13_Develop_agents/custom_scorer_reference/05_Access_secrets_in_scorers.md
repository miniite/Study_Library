---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_scorer_reference/05_Access_secrets_in_scorers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer reference - Access secrets in scorers

[← Metric naming behavior](<04_Metric_naming_behavior.md>) · [Error handling →](<06_Error_handling.md>) · section 5/7 of [Code-based scorer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Reference for custom code-based scorers in MLflow GenAI evaluation: function and class signatures, inputs, outputs, metric naming, error handling, and accessing secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Custom scorers can access [Databricks secrets](<../../26_Security_compliance/secrets/_index.md>) to securely use API keys and credentials. This is useful when integrating external services, such as custom LLM endpoints that require authentication, like Azure OpenAI, AWS Bedrock, and others. This approach works for both [development evaluation](<../evaluate_app/_index.md>) and [production monitoring](<../production_monitoring/_index.md>).

By default, `dbutils` isn't available in the scorer runtime environment. To access secrets in the scorer runtime environment, call `from databricks.sdk.runtime import dbutils` from inside the scorer function.

The following example shows how to access a secret in a custom scorer:

```python
import mlflow
from mlflow.genai.scorers import scorer, ScorerSamplingConfig
from mlflow.entities import Trace, Feedback

@scorer
def custom_llm_scorer(trace: Trace) -> Feedback:
    # Explicitly import dbutils to access secrets
    from databricks.sdk.runtime import dbutils

    # Retrieve your API key from Databricks secrets
    api_key = dbutils.secrets.get(scope='my-scope', key='api-key')

    # Use the API key to call your custom LLM endpoint
    # ... your custom evaluation logic here ...

    return Feedback(
        value="yes",
        rationale="Evaluation completed using custom endpoint"
    )

# Register and start the scorer
custom_llm_scorer.register()
custom_llm_scorer.start(sampling_config = ScorerSamplingConfig(sample_rate=1))
```
