---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tensorflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/tensorflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# TensorFlow

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/tensorflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to train machine learning models on single nodes using TensorFlow and debug machine learning programs using inline TensorBoard. A 10-minute tutorial notebook shows an example of training machine learning models on tabular data with TensorFlow Keras.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/tensorflow](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/tensorflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The open-source version of [TensorFlow](https://github.com/tensorflow/tensorflow) is not compatible with the latest CUDA versions.

TensorFlow will be removed in the next major Databricks Runtime ML version. Azure Databricks recommends you install your own versions as needed.

TensorFlow is an open-source framework for machine learning created by Google. It supports deep-learning and general numerical computations on CPUs, GPUs, and clusters of GPUs.
It is subject to the terms and conditions of the [Apache License 2.0](https://github.com/tensorflow/tensorflow/blob/master/LICENSE).

Databricks Runtime ML includes TensorFlow and TensorBoard, so you can use these libraries without installing any packages. For the version of TensorFlow installed in the Databricks Runtime ML version that you are using, see the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

Note

This guide is not a comprehensive guide on TensorFlow. See the [TensorFlow website](https://www.tensorflow.org/).

## Single node and distributed training

To test and migrate single-machine workflows, use a [Single Node cluster](<../18_Compute/configure/_index.md>).

For distributed training options for deep learning, see [Distributed training](<distributed_training_76c108.md>).

## Tensorflow example notebook

The following notebook shows how you can run TensorFlow (1.x and 2.x) with TensorBoard monitoring on a Single Node cluster.

#### TensorFlow 1.15/2.x notebook

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/tensorflow-single-node.html)

## TensorFlow Keras example notebook

[TensorFlow Keras](https://keras.io/about/) is a deep learning API written in Python that runs on top of the machine learning platform TensorFlow. The 10-minute tutorial notebook shows an example of training machine learning models on tabular data with TensorFlow Keras, including using inline [TensorBoard](<tensorboard.md>).

#### Get started with TensorFlow Keras notebook

[Get notebook](https://docs.databricks.com/notebooks/source/getting-started/get-started-keras-dbr7ml.html)
