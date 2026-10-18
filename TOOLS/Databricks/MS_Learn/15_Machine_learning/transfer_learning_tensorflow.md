---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/transfer_learning_tensorflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/preprocess-data/transfer-learning-tensorflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Featurization for transfer learning

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/preprocess-data/transfer-learning-tensorflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn from an example notebook how to do featurization for transfer learning using pandas UDFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/preprocess-data/transfer-learning-tensorflow](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/preprocess-data/transfer-learning-tensorflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides an example of doing featurization for transfer learning using pandas UDFs.

## Featurization for transfer learning in DL models

Azure Databricks supports featurization with deep learning models. Pre-trained deep learning models can be used to compute features for use in other downstream models. Azure Databricks supports featurization at scale, distributing the computation across a cluster. You can perform featurization with deep learning libraries included in [Databricks Runtime ML](<machine_learning.md>), including TensorFlow and PyTorch.

Azure Databricks also supports [transfer learning](https://en.wikipedia.org/wiki/Transfer_learning), a technique closely related to featurization. Transfer learning allows you to reuse knowledge from one problem domain in a related domain. Featurization is itself a simple and powerful method for transfer learning: computing features using a pre-trained deep learning model transfers knowledge about good features from the original domain.

## Steps to compute features for transfer learning

This article demonstrates how to compute features for transfer learning using a pre-trained TensorFlow model, using the following workflow:

1. Start with a pre-trained deep learning model, in this case an image classification model from `tensorflow.keras.applications`.
2. Truncate the last layer(s) of the model. The modified model produces a tensor of features as output, rather than a prediction.
3. Apply that model to a new image dataset from a different problem domain, computing features for the images.
4. Use these features to train a new model. The following notebook omits this final step. For examples of training a simple model such as logistic regression, see [Train AI and ML models](<train_model.md>).

## Example: Use pandas UDFs for featurization

The following notebook uses [pandas UDFs](<../23_Developers/pandas/_index.md>) to perform the featurization step. pandas UDFs, and their newer variant [Scalar Iterator pandas UDFs](<../23_Developers/pandas/_index.md>), offer flexible APIs, support any deep learning library, and give high performance.

#### Featurization and transfer learning with TensorFlow

[Get notebook](https://docs.databricks.com/notebooks/source/deep-learning/deep-learning-transfer-learning-keras.html)
