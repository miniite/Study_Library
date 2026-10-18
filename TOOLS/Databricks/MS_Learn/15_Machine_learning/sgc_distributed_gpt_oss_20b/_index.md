---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_distributed_gpt_oss_20b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed fine-tuning of OpenAI gpt-oss-20b

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b)

<!-- explainer:start -->
> **From Microsoft Learn** - Fine-tune OpenAI's gpt-oss-20b model using distributed training on AI Runtime (serverless GPU) for large language model customization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-distributed-gpt-oss-20b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-distributed-gpt-oss-20b.html)

Fine-tune OpenAI's [gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b) model with distributed training on AI Runtime. You'll learn how to:

- Apply **LoRA (Low-Rank Adaptation)** to efficiently fine-tune a 20B parameter model
- Use **MXFP4 quantization** to reduce memory requirements during training
- Leverage **distributed data parallelism** across 8 H100 GPUs
- Register the fine-tuned model in Unity Catalog for deployment

**Key concepts:**

- [gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b): OpenAI's 20 billion parameter open-source language model
- [LoRA](https://arxiv.org/abs/2106.09685): Parameter-efficient fine-tuning that trains small adapter layers while freezing the base model
- [MXFP4 quantization](https://huggingface.co/docs/transformers/main/en/quantization/mxfp4): Microscaling 4-bit floating point format that reduces memory usage
- [TRL](https://huggingface.co/docs/trl): Transformer Reinforcement Learning library for supervised fine-tuning
- [AI Runtime](<../ai_runtime.md>): Databricks managed compute that automatically scales GPU resources

## Sections (read in order)

1. [Connect to serverless GPU compute + Configure Unity Catalog and model parameters](<01_Connect_to_serverless_GPU_compute.md>)
2. [Define GPU memory logging utility](<02_Define_GPU_memory_logging_utility.md>)
3. [Define the distributed training function](<03_Define_the_distributed_training_fu.md>)
4. [Check registration parameter](<04_Check_registration_parameter.md>)
5. [Test multilingual reasoning capabilities](<05_Test_multilingual_reasoning_capabi.md>)
