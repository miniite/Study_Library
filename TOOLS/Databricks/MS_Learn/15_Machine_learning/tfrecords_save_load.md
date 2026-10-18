---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tfrecords_save_load"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/tfrecords-save-load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Save Apache Spark DataFrames as TFRecord files

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/tfrecords-save-load)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use spark-tensorflow-connector to save Apache Spark DataFrames to TFRecord files and load TFRecord with TensorFlow.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/tfrecords-save-load](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/load-data/tfrecords-save-load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to use spark-tensorflow-connector to save Apache Spark DataFrames to TFRecord files and load TFRecord with TensorFlow.

The TFRecord file format is a simple record-oriented binary format for ML training data. The [tf.data.TFRecordDataset](https://www.tensorflow.org/api_docs/python/tf/data/TFRecordDataset) class enables you to stream over the contents of one or more TFRecord files as part of an input pipeline.

## Use `spark-tensorflow-connector` library

You can use [spark-tensorflow-connector](https://github.com/tensorflow/ecosystem/tree/master/spark/spark-tensorflow-connector) to save Apache Spark DataFrames to TFRecord files.

`spark-tensorflow-connector` is a library within the [TensorFlow ecosystem](https://github.com/tensorflow/ecosystem)
that enables conversion between Spark DataFrames and [TFRecords](https://www.tensorflow.org/tutorials/load_data/tfrecord#tfrecord_files_in_python) (a popular format for storing data for TensorFlow). With spark-tensorflow-connector, you can use
Spark DataFrame APIs to read TFRecords files into DataFrames and write DataFrames as TFRecords.

Note

The `spark-tensorflow-connector` library is included in [Databricks Runtime for Machine Learning](<machine_learning.md>). To use `spark-tensorflow-connector` on [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/), you need to install the library from Maven. See [Maven or Spark package](<../18_Compute/package_repositories.md#maven-libraries>) for details.

## Example: Load data from TFRecord files with TensorFlow

The example notebook demonstrates how to save data from Apache Spark DataFrames to TFRecord files and load TFRecord files for ML
training.

You can load the TFRecord files using the `tf.data.TFRecordDataset` class. See [Reading a TFRecord file](https://www.tensorflow.org/tutorials/load_data/tfrecord#reading_a_tfrecord_file) from TensorFlow for details.

#### Prepare image data for Distributed DL notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/tfrecords-save-load.html)
