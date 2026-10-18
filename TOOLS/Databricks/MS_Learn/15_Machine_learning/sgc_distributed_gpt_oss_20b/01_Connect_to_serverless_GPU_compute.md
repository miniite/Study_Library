---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_distributed_gpt_oss_20b/01_Connect_to_serverless_GPU_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed fine-tuning of OpenAI gpt-oss-20b - Connect to serverless GPU compute + Configure Unity Catalog and model parameters

[← overview](<_index.md>) · [Define GPU memory logging utility →](<02_Define_GPU_memory_logging_utility.md>) · section 1/5 of [Distributed fine-tuning of OpenAI gpt-oss-20b](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Fine-tune OpenAI's gpt-oss-20b model using distributed training on AI Runtime (serverless GPU) for large language model customization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Connect to serverless GPU compute

This notebook requires serverless GPU compute. To connect:

1. Click the notebook's compute selector in the top right and select **Serverless GPU**
2. On the right side, click the environment button
3. Select **8xH100** as the **Accelerator**
4. Choose **AI v6** environment from the right panel that contains all the required libraries to run this notebook example
5. Click **Apply**

The training function will automatically provision 8 H100 GPUs for distributed training.

Note

This example requires the Databricks AI environment version 6 or above.

Set up the configuration parameters for Unity Catalog registration and model training. You can customize these parameters using the widgets above:

- **uc\_catalog**, **uc\_schema**, **uc\_model\_name**: Unity Catalog location for model registration
- **uc\_volume**: Volume name for storing model checkpoints
- **model**: Hugging Face model identifier (default: openai/gpt-oss-20b)
- **dataset\_path**: Dataset to use for fine-tuning (default: HuggingFaceH4/Multilingual-Thinking)

```python
dbutils.widgets.text("uc_catalog", "main")
dbutils.widgets.text("uc_schema", "default")
dbutils.widgets.text("uc_model_name", "gpt-oss-20b-peft")
dbutils.widgets.text("uc_volume", "checkpoints")
dbutils.widgets.text("model", "openai/gpt-oss-20b")
dbutils.widgets.text("dataset_path", "HuggingFaceH4/Multilingual-Thinking")

UC_CATALOG = dbutils.widgets.get("uc_catalog")
UC_SCHEMA = dbutils.widgets.get("uc_schema")
UC_MODEL_NAME = dbutils.widgets.get("uc_model_name")
UC_VOLUME = dbutils.widgets.get("uc_volume")
HF_MODEL_NAME = dbutils.widgets.get("model")
DATASET_PATH = dbutils.widgets.get("dataset_path")

print(f"UC_CATALOG: {UC_CATALOG}")
print(f"UC_SCHEMA: {UC_SCHEMA}")
print(f"UC_MODEL_NAME: {UC_MODEL_NAME}")
print(f"UC_VOLUME: {UC_VOLUME}")
print(f"HF_MODEL_NAME: {HF_MODEL_NAME}")
print(f"DATASET_PATH: {DATASET_PATH}")

OUTPUT_DIR = f"/Volumes/{UC_CATALOG}/{UC_SCHEMA}/{UC_VOLUME}/{UC_MODEL_NAME}"
print(f"OUTPUT_DIR: {OUTPUT_DIR}")
```

### Choose your dataset

By default, this notebook uses 'HuggingFaceH4/Multilingual-Thinking', which has been specifically curated with translated chain-of-thoughts in multiple languages. You can edit the "Dataset Path" parameter above to use another dataset.
