---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/guardrails"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/guardrails"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guardrails AI scorers

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/guardrails)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Guardrails AI scorers with MLflow to validate LLM outputs for toxicity, PII, jailbreak attempts, secrets, and content quality in your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/guardrails](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/guardrails); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Guardrails AI](https://www.guardrailsai.com/) is a framework for validating LLM outputs using a community-driven hub of validators for safety, PII detection, content quality, and more. MLflow integrates with Guardrails AI so that you can use Guardrails validators as scorers, offering rule-based evaluation without requiring LLM calls.

## Requirements

Install the `guardrails-ai` package:

```python
%pip install guardrails-ai
```

## Quick start

To call a Guardrails AI scorer directly:

```python
from mlflow.genai.scorers.guardrails import ToxicLanguage

scorer = ToxicLanguage(threshold=0.7)
feedback = scorer(
    outputs="This is a professional and helpful response.",
)

print(feedback.value)  # "yes" or "no"
```

To call Guardrails AI scorers using [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate):

```python
import mlflow
from mlflow.genai.scorers.guardrails import ToxicLanguage, DetectPII

eval_dataset = [
    {
        "inputs": {"query": "What is MLflow?"},
        "outputs": "MLflow is an open-source AI engineering platform for agents and LLMs.",
    },
    {
        "inputs": {"query": "How do I contact support?"},
        "outputs": "You can reach us at support@example.com or call 555-0123.",
    },
]

results = mlflow.genai.evaluate(
    data=eval_dataset,
    scorers=[
        ToxicLanguage(threshold=0.7),
        DetectPII(),
    ],
)
```

## Available Guardrails AI scorers

### Safety and content quality

These scorers validate LLM outputs for safety, PII, and content quality concerns.

| Scorer | What does it evaluate? | Guardrails Hub |
| --- | --- | --- |
| [`ToxicLanguage`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.guardrails.ToxicLanguage) | Does the output contain toxic or offensive language? | [Link](https://guardrailsai.com/hub/validator/guardrails/toxic_language) |
| [`NSFWText`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.guardrails.NSFWText) | Does the output contain NSFW or explicit content? | [Link](https://guardrailsai.com/hub/validator/guardrails/nsfw_text) |
| [`DetectJailbreak`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.guardrails.DetectJailbreak) | Does the input contain a jailbreak or prompt injection attempt? | [Link](https://guardrailsai.com/hub/validator/guardrails/detect_jailbreak) |
| [`DetectPII`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.guardrails.DetectPII) | Does the output contain personally identifiable information? | [Link](https://guardrailsai.com/hub/validator/guardrails/detect_pii) |
| [`SecretsPresent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.guardrails.SecretsPresent) | Does the output contain API keys, tokens, or other secrets? | [Link](https://guardrailsai.com/hub/validator/guardrails/secrets_present) |
| [`GibberishText`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.guardrails.GibberishText) | Does the output contain nonsensical or incoherent text? | [Link](https://guardrailsai.com/hub/validator/guardrails/gibberish_text) |

## Create a scorer by name

You can dynamically create a scorer using `get_scorer` by passing the validator name as a string:

```python
from mlflow.genai.scorers.guardrails import get_scorer

scorer = get_scorer(
    validator_name="ToxicLanguage",
    threshold=0.7,
)
feedback = scorer(
    outputs="This is a professional response.",
)
```

## Configuration

Guardrails AI scorers accept validator-specific parameters as keyword arguments to the constructor.

```python
from mlflow.genai.scorers.guardrails import ToxicLanguage, DetectPII, DetectJailbreak

# Toxicity detection with custom threshold
scorer = ToxicLanguage(
    threshold=0.7,
    validation_method="sentence",
)

# PII detection with custom entity types
pii_scorer = DetectPII(
    pii_entities=["CREDIT_CARD", "SSN", "EMAIL_ADDRESS"],
)

# Jailbreak detection with custom sensitivity
jailbreak_scorer = DetectJailbreak(
    threshold=0.9,
)
```

For validator-specific parameters and additional validators, see the [Guardrails AI documentation](https://www.guardrailsai.com/) and the [Guardrails Hub](https://guardrailsai.com/hub).
