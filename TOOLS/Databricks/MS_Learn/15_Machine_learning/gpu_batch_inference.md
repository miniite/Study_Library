---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/gpu_batch_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-batch-inference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch inference

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-batch-inference)

<!-- explainer:start -->
> **From Microsoft Learn** - Run large-scale batch inference on AI Runtime serverless GPUs, including LLM text generation and speech-to-text, with frameworks like Ray Data and vLLM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-batch-inference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-batch-inference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

These examples run large-scale batch inference on AI Runtime serverless GPUs. They cover a range of modalities, such as LLM text generation and speech-to-text, using frameworks like Ray Data, vLLM, and Transformers.

| Example | Interface | Description |
| --- | --- | --- |
| [Qwen2.5-32B batch inference with Ray Data and vLLM](<sgc_raydata_vllm_batch_inference/_index.md>) | Notebook | Run multilingual batch inference with eight persistent vLLM replicas of Qwen2.5-32B-Instruct on 8 H100 GPUs and save the results to Unity Catalog. |
| [Batch speech-to-text with Whisper](<sgc_whisper_batch_inference/_index.md>) | Notebook | Transcribe audio in batches with OpenAI Whisper large-v3-turbo on serverless GPUs, using libraries pre-installed in AI Runtime. |
| [Batch inference with Qwen2.5-7B-Instruct and vLLM](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/data/batch-inference-qwen2.5-7b-instruct-vllm) | CLI | Use Ray Data and vLLM to generate responses on an 8x H100 node and write the results to a Unity Catalog volume as Parquet. |
