---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/dl_best_practices/02_Best_practices_for_loading_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for deep learning on Azure Databricks - Best practices for loading data

[← Resource and environment management](<01_Resource_and_environment_managemen.md>) · [Best practices for training deep learning models →](<03_Best_practices_for_training_deep_l.md>) · section 2/4 of [Best practices for deep learning on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn best practices for each stage of deep learning model development in Databricks from resource management to model serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cloud data storage is typically not optimized for I/O, which can be a challenge for deep learning models that require large datasets. Databricks Runtime ML includes [Delta Lake](<../../21_Tables/delta/_index.md>) to optimize data throughput for deep learning applications.

Databricks recommends using Delta Lake tables for data storage. Delta Lake simplifies ETL and lets you access data efficiently. Especially for images, Delta Lake helps optimize ingestion for both training and inference. The [reference solution for image applications](<../images_etl_inference.md>) provides an example of optimizing ETL for images using Delta Lake.

For very large datasets that do not fit in memory, use streaming approaches:

- [PyTorch IterableDataset](https://docs.pytorch.org/docs/stable/data.html#iterable-style-datasets) for custom streaming logic.
- [Hugging Face datasets](https://huggingface.co/docs/datasets/stream) with streaming for datasets hosted on the Hub or in volumes.
- [Ray Data](https://docs.ray.io/en/latest/data/data.html) for distributed batch data processing.
