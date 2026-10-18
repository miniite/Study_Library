---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_qwen3_5_0_8b/01_Connect_to_serverless_GPU_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B - Connect to serverless GPU compute + Configuration

[← overview](<_index.md>) · [Step 1: Load base model and tokenizer →](<02_Step_1_Load_base_model_and_tokeniz.md>) · section 1/9 of [Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Fine-tune the Qwen3.5-0.8B language model on AI Runtime (serverless GPU) with TRL supervised fine-tuning, then serve it behind a vLLM Model Serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Connect to serverless GPU compute

This notebook requires serverless GPU compute. To connect:

1. Click the notebook's compute selector in the top right and select **Serverless GPU**.
2. On the right side, click the environment button.
3. Select **H100** as the **Accelerator**.
4. Choose **AI v6** from the base environment.
5. Click **Apply**.

The next cell defines widgets for the Unity Catalog location where the fine-tuned model is registered. The model is registered as `{uc_catalog}.{uc_schema}.{uc_model_name}`, and the serving endpoint is named `{uc_model_name}-endpoint`.

Set `deploy_endpoint` to `false` to stop after model registration and the local vLLM test, without deploying a managed serving endpoint.

```python
dbutils.widgets.text("uc_catalog", "main")
dbutils.widgets.text("uc_schema", "default")
dbutils.widgets.text("uc_model_name", "qwen3_5_0_8b_sft")
dbutils.widgets.dropdown("deploy_endpoint", "true", ["true", "false"])

UC_CATALOG = dbutils.widgets.get("uc_catalog")
UC_SCHEMA = dbutils.widgets.get("uc_schema")
UC_MODEL_NAME_BASE = dbutils.widgets.get("uc_model_name")
# Whether to deploy the managed serving endpoint (Steps 8-9). Set to "false" to stop after
# registration and the local vLLM test (for example, on workspaces where entrypoint-based
# Custom Foundation Model serving is not enabled).
DEPLOY_ENDPOINT = dbutils.widgets.get("deploy_endpoint").lower() == "true"

print(f"UC_CATALOG: {UC_CATALOG}")
print(f"UC_SCHEMA: {UC_SCHEMA}")
print(f"UC_MODEL_NAME: {UC_MODEL_NAME_BASE}")
print(f"DEPLOY_ENDPOINT: {DEPLOY_ENDPOINT}")
```

## Import libraries

Load the libraries used throughout the notebook. The AI Runtime v6 environment already includes `torch`, `transformers`, `trl`, and `datasets`, so no installation is required.

```python
import torch
import pandas as pd
from datasets import load_dataset, Dataset
import transformers
from transformers import TrainingArguments, AutoTokenizer, AutoModelForCausalLM
from trl import SFTTrainer, SFTConfig
```
