---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/train_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train AI and ML models

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/)

<!-- explainer:start -->
> **From Microsoft Learn** - Explore examples of training machine learning and deep learning models in Azure Databricks with popular open-source libraries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks offers flexible compute solutions tailored to different machine learning needs, ranging from managed cluster runtimes to fully serverless GPU environments.

| Compute | Description |
| --- | --- |
| [AI Runtime](<ai_runtime.md>) | Serverless GPU compute environment optimized for custom single-node and multi-node deep learning workloads. |
| [Databricks Runtime for Machine Learning](<databricks_runtime_ml.md>) | Classic compute environment with pre-built libraries for classic machine learning and deep learning workloads. |

## AI Runtime (Preview)

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

[AI Runtime](<ai_runtime.md>) is a specialized offering within the Databricks serverless ecosystem. It is optimized for custom single-node and multi-node deep learning workloads, such as fine-tuning LLMs or training computer vision models. For an overview of how [serverless compute](<../17_Architecture/high_level_architecture.md#serverless-compute-plane>) fits into the Databricks architecture, see [Serverless workspace architecture](<../17_Architecture/high_level_architecture.md#serverless-workspace-architecture>).

Key features include:

- **Instant availability**: Removes the need to manage underlying cluster infrastructure, allowing you to connect a notebook directly to serverless GPU resources.
- **High-performance hardware**: Provides access to A10 GPUs for cost-effective tasks.
- **Managed environments**: Offers a default base environment for full customization or an AI environment pre-loaded with common ML packages like Transformers and Ray.
- **Flexible scaling**: Supports distributed training across multiple GPUs and nodes.

## Databricks Runtime for Machine Learning

[Databricks Runtime for Machine Learning](<databricks_runtime_ml.md>) is a specialized runtime that automates the creation of compute resources with pre-built infrastructure. It is designed for users who want a comprehensive, ready-to-use environment for both classic machine learning and deep learning.

Key features include:

- **Pre-installed libraries**: Includes popular libraries like PyTorch, TensorFlow, and XGBoost, which receive frequent updates and optimized support.
- **Compute versatility**: Supports both CPU and GPU-based instance types, including AWS Graviton for improved price-to-performance.
- **Optimization**: Offers integration with Photon to accelerate Spark SQL, DataFrames, and feature engineering tasks.
- **Access control**: Requires dedicated access mode for secure data access through Unity Catalog.
