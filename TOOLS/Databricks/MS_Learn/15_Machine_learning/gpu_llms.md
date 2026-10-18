---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/gpu_llms"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Large language models (LLMs)

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-llms)

<!-- explainer:start -->
> **From Microsoft Learn** - Fine-tune and post-train large language models on AI Runtime with LoRA, full supervised fine-tuning, TRL, Unsloth, Axolotl, and LLM Foundry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-llms](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

These examples fine-tune and post-train large language models (LLMs) on AI Runtime. They cover parameter-efficient methods like Low-Rank Adaptation (LoRA) and full supervised fine-tuning across libraries including TRL, Unsloth, Axolotl, and LLM Foundry. For batch inference examples, see [Batch inference](<gpu_batch_inference.md>).

| Example | Interface | Description |
| --- | --- | --- |
| [Reinforcement learning of Gemma4-2B](<sgc_rl_gemma4_2b/_index.md>) | Notebook | Post-train Gemma4-2B with Group Relative Policy Optimization (GRPO) and Low-Rank Adaptation (LoRA) on a single H100 GPU using Unsloth. |
| [Supervised Fine-tuning (Full) of Qwen3-4B](<sgc_finetune_qwen3_4b/_index.md>) | Notebook | Full-weight fine-tune Qwen3-4B on a single H100 GPU with TRL, using BF16 mixed precision and gradient checkpointing. |
| [Supervised Fine-tuning (LoRA) of Llama-3.2-3B](<sgc_finetune_llama_unsloth/_index.md>) | Notebook | LoRA fine-tune Llama-3.2-3B on a single GPU with the Unsloth library. |
| [Supervised Fine-tuning (LoRA) of GPT-OSS 20B](<sgc_distributed_gpt_oss_20b/_index.md>) | Notebook | LoRA fine-tune GPT-OSS 20B on 8 H100 GPUs with TRL and distributed data parallelism. |
| [Supervised Fine-tuning (Full) of Llama-3.2-1B](<sgc_sft_trl_deepspeed_llama_1b/_index.md>) | Notebook | Full-weight fine-tune Llama-3.2-1B on 8 H100 GPUs with TRL and DeepSpeed ZeRO Stage 3. |
| [Supervised Fine-tuning (LoRA) of Olmo3 7B](<sgc_olmo3_7b_lora_axolotl/_index.md>) | Notebook | LoRA fine-tune Olmo3 7B across multiple GPUs with the Axolotl library. |
| [Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B](<sgc_finetune_qwen3_5_0_8b/_index.md>) | Notebook | Fine-tune Qwen3.5-0.8B on a single H100 GPU with TRL, then serve it behind a vLLM Model Serving endpoint. |
| [Supervised Fine-tuning of Llama-3.2-3B on multi-GPUs](<sgc_finetune_llama_unsloth_distributed.md>) | Notebook | LoRA fine-tune Llama-3.2-3B across multiple GPUs with the Unsloth library. |
| [Supervised Fine-tuning (LoRA) of GPT-OSS 120B](<sgc_gpt_oss_120b_ddp_fsdp.md>) | Notebook | LoRA fine-tune GPT-OSS 120B on 8 H100 GPUs with TRL, using DDP and FSDP. |
| [Training transformers on multi-GPUs](<sgc_distributed_pytorch_fsdp/_index.md>) | Notebook | Train Transformer models using PyTorch Fully Sharded Data Parallel (FSDP) to shard model parameters across multiple GPUs. |
| [Multi-node FSDP fine-tuning of Llama 3.1 8B](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/post-training/sft-llama-3.1-8b-fsdp-multinode) | CLI | Supervised fine-tune Llama 3.1 8B with PyTorch FSDP across two 8x H100 nodes, log training loss to MLflow, and save a consolidated checkpoint. |
| [Multi-node FSDP2 fine-tuning of Qwen3.8-27B](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/post-training/sft-qwen3.8-27b-fsdp2-multinode) | CLI | Supervised fine-tune Qwen3.8-27B with PyTorch FSDP2 across four 8x H100 nodes. |
| [Full-weight fine-tuning of Qwen3-8B for invoice extraction](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/post-training/sft-qwen3-8b-invoice-deepspeed) | CLI | Fine-tune Qwen3-8B for invoice and receipt entity extraction with TRL and DeepSpeed ZeRO-3 on one 8x H100 node. |
| [Supervised fine-tuning of Qwen2.5-3B with Ray Train](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/train/sft-qwen2.5-3b-torchtrainer) | CLI | Use Ray Train to fine-tune Qwen2.5-3B with one distributed data parallel worker per GPU on an 8x H100 node. |
| [LoRA hyperparameter search for Qwen2.5-0.5B](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/tune/hyperparameter-search-qwen2.5-0.5b-lora-asha) | CLI | Use Ray Tune and the asynchronous successive halving algorithm (ASHA) to search LoRA configurations across four A10 GPUs and log the best configuration to MLflow. |

## Video demo

This video walks through the [Supervised Fine-tuning (LoRA) of Llama-3.2-3B](<sgc_finetune_llama_unsloth/_index.md>) example notebook in detail (12 minutes).
