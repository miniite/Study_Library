---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_llama_unsloth/04_Configure_the_supervised_fine_tuni"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Finetune Llama-3.2-3B with Unsloth - Configure the supervised fine-tuning trainer

[← Load and format the training dataset](<03_Load_and_format_the_training_datas.md>) · [Merge LoRA adapters and register in Unity Catalog →](<05_Merge_LoRA_adapters_and_register_i.md>) · section 4/5 of [Finetune Llama-3.2-3B with Unsloth](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Fine-tune Llama-3.2-3B with the Unsloth library and LoRA for parameter-efficient training on a single GPU on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-llama-unsloth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set up the `SFTTrainer` with training hyperparameters including batch size, learning rate, and optimizer settings. The trainer is configured to run for 25 steps with MLflow tracking enabled. Response-only training ensures the model learns only from assistant responses, not user prompts, improving training efficiency.

```python
from trl import SFTTrainer, SFTConfig
from transformers import DataCollatorForSeq2Seq
from unsloth import is_bfloat16_supported
from unsloth.chat_templates import train_on_responses_only
import mlflow

trainer = SFTTrainer(
    model = model,
    processing_class = tokenizer,
    train_dataset = dataset,
    data_collator = DataCollatorForSeq2Seq(tokenizer = tokenizer),
    args = SFTConfig(
        dataset_text_field = "text",
        max_length = max_seq_length,
        dataset_num_proc = 6,
        packing = False, # Can make training 5x faster for short sequences.
        per_device_train_batch_size = 2,
        gradient_accumulation_steps = 4,
        warmup_steps = 5,
        # num_train_epochs = 1, # Set this for 1 full training run.
        max_steps = 25,
        learning_rate = 2e-4,
        fp16 = not is_bfloat16_supported(),
        bf16 = is_bfloat16_supported(),
        logging_steps = 1,
        optim = "adamw_8bit",
        weight_decay = 0.01,
        lr_scheduler_type = "linear",
        seed = 3407,
        output_dir = OUTPUT_DIR,
        report_to = "mlflow", # Use MLflow to track model metrics
    ),
)

trainer = train_on_responses_only(
    trainer,
    instruction_part = "<|start_header_id|>user<|end_header_id|>\n\n",
    response_part = "<|start_header_id|>assistant<|end_header_id|>\n\n",
    num_proc=1)
```

## Execute the training loop

Run the fine-tuning process within an MLflow run to automatically track training metrics (loss, learning rate, etc.) and system metrics (GPU utilization, memory usage). The training runs for 25 steps as configured in the trainer, with checkpoints saved to the Unity Catalog volume.

```python
import mlflow
with mlflow.start_run(
    run_name='finetune-llama-3.2-3b-unsloth',
    log_system_metrics=True
):
    trainer.train()
```
