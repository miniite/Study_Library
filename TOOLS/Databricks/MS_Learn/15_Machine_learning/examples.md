---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI Runtime examples

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/)

<!-- explainer:start -->
> **From Microsoft Learn** - Examples for AI Runtime, including notebook tutorials and runnable Databricks CLI recipes for model training, inference, and fine-tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

AI Runtime provides serverless GPU compute for inference, training, and fine-tuning AI and deep learning models. The pages below group notebook tutorials and Databricks CLI recipes by task: classic ML, recommendation systems, computer vision, post-training open-source LLMs, batch inference, and multi-GPU distributed training.

Notebook examples are included in the documentation. Databricks CLI examples link to the [AI Runtime Cookbook](https://github.com/databricks-solutions/ai-runtime-cookbook) on GitHub, where you can clone the repository and run its workload configurations and source code.

| Task | Description |
| --- | --- |
| [Classic machine learning](<gpu_classic_ml.md>) | Examples for traditional machine learning tasks including XGBoost training, zero-shot tabular prediction, and time series forecasting. |
| [Recommendation systems](<gpu_recommendation.md>) | Examples for building recommendation systems using modern deep learning approaches like two-tower models. |
| [Computer vision](<gpu_computer_vision.md>) | Examples for computer vision tasks including object detection and image classification. |
| [Post-training OSS models (LLMs)](<gpu_llms.md>) | Examples for fine-tuning and post-training open-source large language models, including parameter-efficient methods. |
| [Batch inference](<gpu_batch_inference.md>) | Examples for large-scale batch inference with Ray Data and vLLM across multiple GPUs. |
| [Multi-GPU distributed training](<gpu_distributed_training.md>) | Examples for scaling training across multiple GPUs and nodes using the Serverless GPU API. |
