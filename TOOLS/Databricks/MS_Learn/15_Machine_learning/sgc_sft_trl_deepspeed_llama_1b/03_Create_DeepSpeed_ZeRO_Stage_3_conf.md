---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_sft_trl_deepspeed_llama_1b/03_Create_DeepSpeed_ZeRO_Stage_3_conf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Llama 3.2 1B using AI Runtime - Create DeepSpeed ZeRO Stage 3 configuration

[← Configure Unity Catalog and environment variables](<02_Configure_Unity_Catalog_and_enviro.md>) · [Define training parameters →](<04_Define_training_parameters.md>) · section 3/8 of [Fine-tune Llama 3.2 1B using AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Fully fine-tune Llama 3.2 1B with supervised fine-tuning and DeepSpeed ZeRO Stage 3 on 8 H100 GPUs on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

DeepSpeed ZeRO (Zero Redundancy Optimizer) Stage 3 partitions model parameters, gradients, and optimizer states across all GPUs to reduce memory consumption per GPU. This enables training of large models that wouldn't fit in a single GPU's memory.

Key configuration settings:

- **bf16 enabled**: Uses bfloat16 precision for faster training and reduced memory usage
- **Stage 3 optimization**: Partitions all model states across GPUs
- **No CPU offloading**: Keeps all data on GPUs for maximum performance on H100 hardware
- **Overlap communication**: Overlaps gradient communication with computation for efficiency

```python
def create_deepspeed_config(stage: int):
    """Create a DeepSpeed ZeRO configuration for single-node 8xH100 training."""

    deepspeed_config = {
        "fp16": {
            "enabled": False
        },
        "bf16": {
            "enabled": True
        },
        "zero_optimization": {
            "stage": stage,
            "offload_optimizer": {
                "device": "none"
            },
            "offload_param": {
                "device": "none"
            },
            "overlap_comm": True,
            "contiguous_gradients": True,
            "sub_group_size": 1e9,
            "reduce_bucket_size": "auto",
            "stage3_prefetch_bucket_size": "auto",
            "stage3_param_persistence_threshold": 0,
            "stage3_max_live_parameters": 1e9,
            "stage3_max_reuse_distance": 1e9,
            "stage3_gather_16bit_weights_on_model_save": True
        },
        "gradient_accumulation_steps": 1,
        "gradient_clipping": "auto",
        "steps_per_print": 2000,
        "train_batch_size": "auto",
        "train_micro_batch_size_per_gpu": "auto",
        "wall_clock_breakdown": False
    }

    return deepspeed_config

# Create DeepSpeed configuration
zero_stage = 3
deepspeed_config = create_deepspeed_config(zero_stage)
print(f"⚙️  DeepSpeed ZeRO Stage {zero_stage} configuration created")
```
