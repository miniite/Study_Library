---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/gpu_ddp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-ddp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed Data Parallel (DDP) training

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-ddp)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Distributed Data Parallel (DDP) for multi-GPU training on AI Runtime, with example notebooks for PyTorch, TRL, Unsloth, Axolotl, and Lightning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-ddp](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-ddp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page has notebook examples for using [Distributed Data Parallel (DDP)](https://docs.pytorch.org/docs/stable/nn.html#module-torch.nn.parallel) training on AI Runtime. DDP is the most common parallelism technique for distributed training, where the full model is replicated on each GPU and data batches are split across GPUs.

## When to use DDP

Use DDP when:

- Your model fits completely in a single GPU's memory
- You want to scale training by increasing data throughput
- You need the simplest distributed training approach with automatic support in most frameworks

For larger models that don't fit in single GPU memory, consider [FSDP](<gpu_fsdp.md>) or [DeepSpeed](<gpu_deepspeed.md>) instead.

## Examples

| Tutorial | Description |
| --- | --- |
| [Training a simple multilayer perceptron (MLP) neural network using PyTorch DDP](#pytorch-ddp) | This notebook demonstrates distributed training of a simple multilayer perceptron (MLP) neural network using PyTorch's DDP module on Azure Databricks with serverless GPU resources. |
| [Training OpenAI GPT-OSS 20B model on 8xH100 using TRL and DDP](<sgc_distributed_gpt_oss_20b/_index.md>) | This notebook demonstrates how to use the [Serverless GPU Python API](https://api-docs.databricks.com/python/serverless_gpu/index.html) to run supervised fine-tuning (SFT) on the GPT-OSS 20B model from Hugging Face using the [Transformer Reinforcement Learning (TRL)](https://huggingface.co/docs/trl/en/index) library. This example leverages DDP across all 8 H100 GPUs on the node to scale the global batch size. |
| [Distributed fine-tuning Llama 3.2 3B using Unsloth](<sgc_finetune_llama_unsloth_distributed.md>) | This notebook demonstrates how to use the [Serverless GPU Python API](https://api-docs.databricks.com/python/serverless_gpu/index.html) to fine-tune a Llama 3.2 3B model with [Unsloth](https://unsloth.ai/) library across 8 A10 GPUs. Unsloth provides memory-efficient training optimizations and uses DDP under the hood through Hugging Face Accelerate. |
| [Distributed fine-tuning Olmo3 7B using Axolotl](<sgc_olmo3_7b_lora_axolotl/_index.md>) | This notebook demonstrates how to use the [Serverless GPU Python API](https://api-docs.databricks.com/python/serverless_gpu/index.html) to fine-tune an Olmo3 7B model with [Axolotl](https://docs.axolotl.ai/) library across 16 H100 GPUs. Axolotl is designed to streamline post-training and fine-tuning for the latest LLMs. |
| [Training a two-tower recommender system using PyTorch Lightning](#lightning-ddp) | This notebook demonstrates how to train a two-tower recommendation model using PyTorch Lightning on serverless GPU. PyTorch Lightning provides a high-level interface that automatically handles DDP configuration for multi-GPU training. The example includes data preparation using Mosaic Streaming (MDS) format and distributed training across A10 or H100 GPUs. See the [Deep learning recommendation examples](<gpu_recommendation.md>) page for the complete notebooks. |

## Training a simple multilayer perceptron (MLP) neural network using PyTorch DDP

The following notebook demonstrates distributed training of a simple multilayer perceptron (MLP) neural network using PyTorch's DDP module on Azure Databricks with serverless GPU resources.

#### PyTorch DDP

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-distributed-pytorch-ddp.html)

## Training a two-tower recommender system using PyTorch Lightning

This notebook demonstrates how to train a two-tower recommendation model using PyTorch Lightning on AI Runtime. PyTorch Lightning provides a high-level interface that automatically handles DDP configuration for multi-GPU training. The example includes data preparation using Mosaic Streaming (MDS) format and distributed training across A10 or H100 GPUs.

See the [Deep learning recommendation examples](<gpu_recommendation.md>) page for the complete notebooks.
