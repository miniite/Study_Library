---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/gpu_deepspeed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-deepspeed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training using DeepSpeed

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-deepspeed)

<!-- explainer:start -->
> **From Microsoft Learn** - Use DeepSpeed and its ZeRO optimizer stages on AI Runtime for memory-efficient large-model training, with an example notebook for supervised fine-tuning with TRL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-deepspeed](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-deepspeed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page has notebook examples for distributed training using [DeepSpeed](https://github.com/deepspeedai/DeepSpeed) on AI Runtime. DeepSpeed provides advanced memory optimization techniques through its ZeRO (Zero Redundancy Optimizer) stages, enabling efficient training of large models.

## When to use DeepSpeed

Use DeepSpeed when:

- You need advanced memory optimization beyond standard FSDP
- You want fine-grained control over optimizer state sharding (ZeRO Stage 1, 2, or 3)
- You need additional features like gradient accumulation fusion or CPU offloading
- You're working with large language models (1B to 100B+ parameters)

For simpler use cases, consider [DDP](<gpu_ddp.md>). For PyTorch-native large model training, see [FSDP](<gpu_fsdp.md>).

## Examples

| Tutorial | Description |
| --- | --- |
| [Supervised fine-tuning using TRL and DeepSpeed ZeRO Stage 3](<sgc_sft_trl_deepspeed_llama_1b/_index.md>) | Use the Serverless GPU Python API to run supervised fine-tuning (SFT) using the Transformer Reinforcement Learning (TRL) library with DeepSpeed ZeRO Stage 3 optimization on a single node A10 GPU. |
