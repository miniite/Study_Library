---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_sft_trl_deepspeed_llama_1b/04_Define_training_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Llama 3.2 1B using AI Runtime - Define training parameters

[← Create DeepSpeed ZeRO Stage 3 configuration](<03_Create_DeepSpeed_ZeRO_Stage_3_conf.md>) · [Define the distributed training function →](<05_Define_the_distributed_training_fu.md>) · section 4/8 of [Fine-tune Llama 3.2 1B using AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Fully fine-tune Llama 3.2 1B with supervised fine-tuning and DeepSpeed ZeRO Stage 3 on 8 H100 GPUs on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure the supervised fine-tuning parameters:

- **Model**: Llama 3.2 1B Instruct, a compact model suitable for H100 GPUs
- **Dataset**: Capybara dataset from the TRL library for conversational AI training
- **Batch size**: 2 per device with 4 gradient accumulation steps for effective batch size of 64
- **Learning rate**: 2e-4 with cosine scheduler and warmup
- **Training steps**: 60 steps for demonstration (increase for full training)

The configuration uses bfloat16 precision and gradient checkpointing to optimize memory usage.

```python
def create_training_config():
    """Create training configuration for TRL SFT."""

    # Model and dataset configuration (not part of TrainingArguments)
    model_config = {
        "model_name": "meta-llama/Llama-3.2-1B-Instruct",  # Small Llama model suitable for 8xH100
        "dataset_name": "trl-lib/Capybara"
    }

    # Training arguments that will be passed directly to TrainingArguments
    training_args_config = {
        "output_dir": CHECKPOINT_DIR,
        "per_device_train_batch_size": 2,
        "per_device_eval_batch_size": 2,
        "gradient_accumulation_steps": 1,
        "learning_rate": 2e-4,
        "max_steps": 60,   # TO DO remove when fine-tuning on full dataset. Demo purposes only.
        "logging_steps": 10,
        "save_steps": 30,
        "eval_steps": 30,
        "eval_strategy": "steps",
        "warmup_steps": 10,
        "lr_scheduler_type": "cosine",
        "gradient_checkpointing": False,
        "fp16": False,
        "bf16": True,
        "optim": "adamw_torch",
        "remove_unused_columns": False,
        "run_name": f"llama3.2-1b-fft-zero3",
        "report_to": "mlflow",
        "save_total_limit": 2,
        "load_best_model_at_end": True,
        "metric_for_best_model": "eval_loss",
        "greater_is_better": False,
    }

    return model_config, training_args_config

# Create training configuration
model_config, training_args_config = create_training_config()

print("📊 Training Configuration:")
print(f"  🤖 Model: {model_config['model_name']}")
print(f"  📚 Dataset: {model_config['dataset_name']}")
print(f"  🎯 Batch size: {training_args_config['per_device_train_batch_size']}")
print(f"  📈 Learning rate: {training_args_config['learning_rate']}")
```
