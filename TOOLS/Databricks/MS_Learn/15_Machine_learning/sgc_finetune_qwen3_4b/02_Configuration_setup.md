---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_qwen3_4b/02_Configuration_setup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Full fine-tuning of Qwen3-4B - Configuration setup

[← Full fine-tuning vs LoRA decision matrix](<01_Full_fine_tuning_vs_LoRA_decision.md>) · [Initialize model and tokenizer →](<03_Initialize_model_and_tokenizer.md>) · section 2/5 of [Full fine-tuning of Qwen3-4B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Full-weight fine-tune the Qwen3-4B large language model on a single H100 GPU with AI Runtime (serverless GPU) for maximum model customization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3-4b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Unity Catalog integration

The next cell configures where your fine-tuned model will be stored and registered:

- **Catalog & Schema**: Organize models within your Unity Catalog namespace (default: `main.default`)
- **Model Name**: The registered model name in Unity Catalog for governance and deployment
- **Volume**: Unity Catalog volume for storing model checkpoints during training

These widgets allow you to customize the storage location without editing code. The model will be registered as `{catalog}.{schema}.{model_name}` for easy access and version control.

### Training hyperparameters

The cell also defines key training parameters:

- **Model & Dataset**: Qwen3-4B with the Capybara conversational dataset
- **Batch Size (1)**: Number of examples per GPU per training step, kept small to fit a full fine-tune in memory
- **Gradient Accumulation (8)**: Accumulates gradients over 8 batches for an effective batch size of 8
- **Learning Rate (2e-5)**: Conservative rate appropriate for full fine-tuning
- **Max steps (50)**: Caps training at 50 steps for a fast demonstration run
- **Logging & Checkpointing**: Saves progress every 25 steps, logs metrics every 10 steps

```python
dbutils.widgets.text("uc_catalog", "main")
dbutils.widgets.text("uc_schema", "default")
dbutils.widgets.text("uc_model_name", "qwen3_4b_assistant")
dbutils.widgets.text("uc_volume", "checkpoints")

UC_CATALOG = dbutils.widgets.get("uc_catalog")
UC_SCHEMA = dbutils.widgets.get("uc_schema")
UC_MODEL_NAME = dbutils.widgets.get("uc_model_name")
UC_VOLUME = dbutils.widgets.get("uc_volume")

print(f"UC_CATALOG: {UC_CATALOG}")
print(f"UC_SCHEMA: {UC_SCHEMA}")
print(f"UC_MODEL_NAME: {UC_MODEL_NAME}")
print(f"UC_VOLUME: {UC_VOLUME}")

# MLflow and Unity Catalog configuration

# Model selection
MODEL_NAME = "Qwen/Qwen3-4B"
DATASET_NAME = "trl-lib/Capybara"
OUTPUT_DIR = f"/Volumes/{UC_CATALOG}/{UC_SCHEMA}/{UC_VOLUME}/{UC_MODEL_NAME}"

# Training hyperparameters
BATCH_SIZE = 1
GRADIENT_ACCUMULATION_STEPS = 8
LEARNING_RATE = 2e-5
MAX_STEPS = 50
EVAL_STEPS = 25
LOGGING_STEPS = 10
SAVE_STEPS = 25
```

## Load and prepare dataset

The next cell loads the training dataset and prepares it for fine-tuning:

- **Dataset**: [trl-lib/Capybara](https://huggingface.co/datasets/trl-lib/Capybara) - high-quality conversational data optimized for instruction following
- **Train/validation split**: Creates a 90/10 split if no test set exists
- **Data validation**: Ensures proper formatting for conversational fine-tuning

```python
dataset = load_dataset(DATASET_NAME)
print(f"✓ Dataset loaded: {dataset}")

if "test" not in dataset:
    print("Creating validation split from training data...")
    dataset = dataset["train"].train_test_split(test_size=0.1, seed=42)
    print("✓ Data split: 90% train, 10% validation")
```
