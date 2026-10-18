---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_prompts/01_Prerequisites_Step_1_Configure_you"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate and compare prompt versions - Prerequisites + Step 1: Configure your environment

[← overview](<_index.md>) · [Step 2: Create prompt versions →](<02_Step_2_Create_prompt_versions.md>) · section 1/6 of [Evaluate and compare prompt versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to evaluate different prompt versions to identify the most effective ones for your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

This guide requires:

- MLflow 3.1.0 or higher.
- OpenAI API access or Databricks Model Serving.
- Unity Catalog schema with `CREATE FUNCTION`, `EXECUTE`, and `MANAGE` privileges.

## Best practices

1. **Start simple**: Begin with basic prompts and iteratively improve based on evaluation results.
2. **Use consistent datasets**: Evaluate all versions against the same data for fair comparison.
3. **Track everything**: Log prompt versions, evaluation results, and deployment decisions.
4. **Test edge cases**: Include challenging examples in your evaluation dataset.
5. **Monitor production**: Continue evaluating prompts after deployment to catch degradation.
6. **Document changes**: Use meaningful commit messages to track why changes were made.

Note

You need `CREATE FUNCTION`, `EXECUTE`, and `MANAGE` privileges on both the catalog and schema to create prompts and evaluation datasets.

First, set up your Unity Catalog schema and install required packages:

```python
# Install required packages
%pip install --upgrade "mlflow[databricks]>=3.1.0" "openai>=1.0.0"
dbutils.library.restartPython()

# Configure your Unity Catalog schema
import mlflow
import pandas as pd
from openai import OpenAI
import uuid

CATALOG = "main"        # Replace with your catalog name
SCHEMA = "default"      # Replace with your schema name

# Create unique names for the prompt and dataset
SUFFIX = uuid.uuid4().hex[:8]  # Short unique suffix
PROMPT_NAME = f"{CATALOG}.{SCHEMA}.summary_prompt_{SUFFIX}"
EVAL_DATASET_NAME = f"{CATALOG}.{SCHEMA}.summary_eval_{SUFFIX}"

print(f"Prompt name: {PROMPT_NAME}")
print(f"Evaluation dataset: {EVAL_DATASET_NAME}")

# Set up OpenAI client
client = OpenAI()
```
