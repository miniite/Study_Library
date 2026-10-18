---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ddl_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/ddl-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare data for distributed training

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/ddl-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to prepare data for distributed training of machine learning models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/ddl-data](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/ddl-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes methods for preparing data for distributed training.

For very large datasets that do not fit in memory, use streaming approaches:

- [PyTorch IterableDataset](https://docs.pytorch.org/docs/stable/data.html#iterable-style-datasets) for custom streaming logic.
- [Hugging Face datasets](https://huggingface.co/docs/datasets/stream) with streaming for datasets hosted on the Hub or in volumes.
- [Ray Data](https://docs.ray.io/en/latest/data/data.html) for distributed batch data processing.

## TFRecord

You can also use TFRecord format as the data source for distributed deep learning.
TFRecord format is a simple record-oriented binary format that many TensorFlow applications use for
training data.

[tf.data.TFRecordDataset](https://www.tensorflow.org/api_docs/python/tf/data/TFRecordDataset) is
the TensorFlow dataset, which is comprised of records from TFRecords files.
For more details about how to consume TFRecord data, see the TensorFlow guide
[Consuming TFRecord data](https://www.tensorflow.org/guide/data#consuming_tfrecord_data).

The following articles describe and illustrate the recommended ways to save your data to TFRecord files and load TFRecord files:

- [Save Apache Spark DataFrames as TFRecord files](<tfrecords_save_load.md>)
