---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_llama_unsloth/01_Requirements_Serverless_GPU_comput"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Finetune Llama-3.2-3B with Unsloth - Requirements: Serverless GPU compute + Configure Unity Catalog and model settings

[← overview](<_index.md>) · [Apply LoRA adapters for efficient fine-tuning →](<02_Apply_LoRA_adapters_for_efficient.md>) · section 1/5 of [Finetune Llama-3.2-3B with Unsloth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Fine-tune Llama-3.2-3B with the Unsloth library and LoRA for parameter-efficient training on a single GPU on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements: Serverless GPU compute

This notebook requires GPU compute with an A10 accelerator.

1. Select **A10** as the accelerator from Hardware option in the environment panel
2. Select **AI v6** from the Base environment option in the environment panel
3. Click **Apply**.

Note: Compute provisioning can take up to 8 minutes.

## Required libraries

The Databricks AI v6 environment does not include Unsloth. Install Unsloth before continuing.

```python
%pip install unsloth==2026.9.4
```

Define Unity Catalog locations for storing model checkpoints and the final registered model. The configuration includes:

- Unity Catalog namespace (catalog, schema, model name, volume)
- Base model selection (Llama-3.2-3B-Instruct from Unsloth)
- Output directory for saving checkpoints
- Training dataset (FineTome-100k)

```python
dbutils.widgets.text("uc_catalog", "main")
dbutils.widgets.text("uc_schema", "default")
dbutils.widgets.text("uc_model_name", "llama-3_2-3b")
dbutils.widgets.text("uc_volume", "checkpoints")

UC_CATALOG = dbutils.widgets.get("uc_catalog")
UC_SCHEMA = dbutils.widgets.get("uc_schema")
UC_MODEL_NAME = dbutils.widgets.get("uc_model_name")
UC_VOLUME = dbutils.widgets.get("uc_volume")

print(f"UC_CATALOG: {UC_CATALOG}")
print(f"UC_SCHEMA: {UC_SCHEMA}")
print(f"UC_MODEL_NAME: {UC_MODEL_NAME}")
print(f"UC_VOLUME: {UC_VOLUME}")

# Model selection - Choose based on your compute constraints
MODEL_NAME = "unsloth/Llama-3.2-3B-Instruct" # or choose "unsloth/Llama-3.2-1B-Instruct"
OUTPUT_DIR = f"/Volumes/{UC_CATALOG}/{UC_SCHEMA}/{UC_VOLUME}/{UC_MODEL_NAME}"
DATASET_NAME = "mlabonne/FineTome-100k"

print(f"MODEL_NAME: {MODEL_NAME}")
print(f"OUTPUT_DIR: {OUTPUT_DIR}")
print(f"DAASET_NAME: {DATASET_NAME}")
```

## Load the base model and tokenizer

Load the Llama-3.2-3B-Instruct model using Unsloth's `FastLanguageModel`. This configures the model with a maximum sequence length of 2048 tokens and automatic dtype detection for optimal performance on the available GPU.

```python
from unsloth import FastLanguageModel
max_seq_length = 2048 # Choose any!
dtype = None # None for auto detection. Float16 for Tesla T4, V100, Bfloat16 for Ampere+
load_in_4bit = False # Use 4bit quantization to reduce memory usage. Can be False.

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name = MODEL_NAME,
    max_seq_length = max_seq_length,
    dtype = dtype,
    load_in_4bit = load_in_4bit,
    # token = "hf_...", # use one if using gated models like meta-llama/Llama-2-7b-hf
)
```
