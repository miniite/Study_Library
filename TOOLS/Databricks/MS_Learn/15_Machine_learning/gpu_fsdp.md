---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/gpu_fsdp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-fsdp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fully Sharded Data Parallel (FSDP) training

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-fsdp)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Fully Sharded Data Parallel (FSDP) on AI Runtime to train very large models that exceed single-GPU memory, with example notebooks for PyTorch FSDP2 and TRL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-fsdp](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-fsdp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page has notebook examples for using [Fully Sharded Data Parallel (FSDP)](https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html) training on AI Runtime. FSDP shards model parameters, gradients, and optimizer states across GPUs, enabling training of very large models that don't fit in a single GPU's memory.

## When to use FSDP

Use FSDP when:

- Your model is too large to fit in a single GPU's memory
- You need to train models in the 20B to 120B+ parameter range
- You want more memory efficiency than DDP provides

For smaller models that fit in single GPU memory, consider [DDP](<gpu_ddp.md>) for simplicity. For advanced memory optimization features, see [DeepSpeed](<gpu_deepspeed.md>).

## Examples

| Tutorial | Description |
| --- | --- |
| [Training a Transformer model with 10-million parameters using FSDP2](<sgc_distributed_pytorch_fsdp/_index.md>) | This notebook demonstrates distributed training of a 10-million parameter Transformer model using [FSDP2](https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html) library. |
| [Training OpenAI GPT-OSS 120B model using TRL and FSDP](<sgc_gpt_oss_120b_ddp_fsdp.md>) | This notebook demonstrates how to run supervised fine-tuning (SFT) on a GPT-OSS 120B model using [FSDP2](https://docs.pytorch.org/tutorials/intermediate/FSDP_tutorial.html) and the [Transformer Reinforcement Learning (TRL)](https://huggingface.co/docs/trl/en/index) library. This example leverages FSDP to reduce memory consumption and DDP to scale the global batch size across 8 H100 GPUs. |
