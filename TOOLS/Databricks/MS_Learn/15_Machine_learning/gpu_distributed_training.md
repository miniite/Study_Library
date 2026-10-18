---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/gpu_distributed_training"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Multi-GPU distributed training

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-distributed-training)

<!-- explainer:start -->
> **From Microsoft Learn** - Scale multi-GPU training on AI Runtime using DDP, FSDP, or DeepSpeed with notebook tutorials and runnable Databricks CLI recipes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

These examples scale model training across multiple GPUs and nodes on AI Runtime. The notebook examples use the `serverless_gpu` Python API on attached GPU compute. The Databricks CLI examples provide workload configurations and source code for single-node and multi-node training.

Note

Notebook-based multi-GPU distributed training is supported on H100 GPUs.

## Choose your parallelism technique

Choose a parallelism technique based on your model size, available GPU memory, and performance requirements. The following table compares the options.

| **Technique** | **When to use** |
| --- | --- |
| **DDP (Distributed Data Parallel)** | Full model fits in single GPU memory; need to scale data throughput |
| **FSDP (Fully Sharded Data Parallel)** | Very large models that don't fit in single GPU memory |
| **DeepSpeed ZeRO** | Large models with advanced memory optimization needs |

For detailed information about each technique, see [DDP](<gpu_ddp.md>), [FSDP](<gpu_fsdp.md>), and [DeepSpeed](<gpu_deepspeed.md>).

For advice and patterns to make your training pipeline more efficient and resilient, see the [performance and resiliency guide](<performance_and_resiliency/_index.md>).

## Notebook examples by technique and framework

The following table organizes notebook examples by the framework or library and the parallelism technique applied. Multiple notebooks might appear in a single cell.

| **Framework/Library** | **DDP examples** | **FSDP examples** | **DeepSpeed examples** |
| --- | --- | --- | --- |
| **PyTorch (native)** | [Simple MLP neural network](<gpu_ddp.md#pytorch-ddp>) [RetinaNet image detection](<sgc_retinanet_image_detection_model_training/_index.md>) | [10M parameter transformer](<sgc_distributed_pytorch_fsdp/_index.md>) | — |
| **[Huggingface TRL](https://huggingface.co/docs/trl/en/index)** | [Fine-tune Gpt OSS 20B](<sgc_distributed_gpt_oss_20b/_index.md>) | [Fine-tune Gpt OSS 120B](<sgc_gpt_oss_120b_ddp_fsdp.md>) | [Fine-tune Llama 3.2 1B](<sgc_sft_trl_deepspeed_llama_1b/_index.md>) |
| **[Unsloth](https://unsloth.ai/)** | [Fine-tune Llama 3.2 3B](<sgc_finetune_llama_unsloth_distributed.md>) | — | — |
| **[Axolotl](https://docs.axolotl.ai/)** | [Fine-tune Olmo3 7B](<sgc_olmo3_7b_lora_axolotl/_index.md>) | — | — |
| **[Lightning](https://lightning.ai/)** | [Two-tower recommender system](<gpu_recommendation.md>) | — | — |

## CLI examples

The following examples link to runnable recipes in the [AI Runtime Cookbook](https://github.com/databricks-solutions/ai-runtime-cookbook).

| Example | Technique | Description |
| --- | --- | --- |
| [ResNet-50 fine-tuning with Ray Train](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/train/resnet50-imagenette) | DDP | Fine-tune ResNet-50 with one Ray Train worker per A10 GPU across two nodes. |
| [Qwen2.5-3B fine-tuning with Ray Train](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/train/sft-qwen2.5-3b-torchtrainer) | DDP | Fine-tune Qwen2.5-3B with one Ray Train worker per GPU on an 8x H100 node. |
| [Multi-node fine-tuning of Llama 3.1 8B](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/post-training/sft-llama-3.1-8b-fsdp-multinode) | FSDP | Fine-tune Llama 3.1 8B with PyTorch FSDP across two 8x H100 nodes. |
| [Multi-node fine-tuning of Qwen3.8-27B](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/post-training/sft-qwen3.8-27b-fsdp2-multinode) | FSDP2 | Fine-tune Qwen3.8-27B with PyTorch FSDP2 across four 8x H100 nodes. |
| [Qwen3-8B fine-tuning for invoice extraction](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/post-training/sft-qwen3-8b-invoice-deepspeed) | DeepSpeed ZeRO-3 | Fine-tune Qwen3-8B for invoice and receipt entity extraction with TRL on one 8x H100 node. |

## Get started in a notebook

Use the following tutorials to get started with the serverless GPU Python library for distributed training:

| Tutorial | Description |
| --- | --- |
| [AI Runtime with H100 GPUs](<sgc_api_h100_starter.md>) | Learn how to use Databricks AI Runtime with H100 accelerators to run distributed GPU workloads using the serverless\_gpu Python library. |
