---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/xgboost"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/xgboost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use XGBoost on Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/xgboost)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to train machine learning models using XGBoost in Azure Databricks. Examples of single-node and distributed training using Python, PySpark, and Scala.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/xgboost](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/xgboost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides examples of training machine learning models using XGBoost in Azure Databricks. Databricks Runtime for Machine Learning includes XGBoost libraries for both Python and Scala. You can train XGBoost models on an individual machine or in a distributed fashion.

## Train XGBoost models on a single node

You can train models using the Python `xgboost` package. This package supports only single node workloads. To train a PySpark ML pipeline and take advantage of distributed training, see [Distributed training of XGBoost models](#xgboost-pyspark).

#### XGBoost Python notebook

[Get notebook](https://docs.databricks.com/notebooks/source/xgboost-python.html)

## Distributed training of XGBoost models

For distributed training of XGBoost models, Databricks includes PySpark estimators based on the `xgboost` package. In Databricks Runtime 16.4 LTS ML and below, Databricks also includes the Scala package `xgboost-4j`. For details and example notebooks, see the following:

- [Distributed training of XGBoost models using `xgboost.spark`](<xgboost_spark.md>) (Databricks Runtime 12.0 ML and above)
- [Distributed training of XGBoost models using `sparkdl.xgboost`](<sparkdl_xgboost.md>) (deprecated starting with Databricks Runtime 12.0 ML)
- [Distributed training of XGBoost models using Scala](<xgboost_scala.md>)

## Install XGBoost on Azure Databricks

If you need to install XGBoost on Databricks Runtime or use a different version than the one pre-installed with Databricks Runtime ML, follow these instructions.

### Install XGBoost on Databricks Runtime ML

XGBoost is included in Databricks Runtime ML. You can use these libraries in Databricks Runtime ML without installing any packages.

For the version of XGBoost installed in the Databricks Runtime ML version you are using, see the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). To install other Python versions in Databricks Runtime ML, install XGBoost as a [Databricks PyPI library](<../18_Compute/libraries/_index.md>). Specify it as the following and replace `<xgboost version>` with the desired version.

```python
xgboost==<xgboost version>
```

### Install XGBoost on Databricks Runtime

- **Python package**: Execute the following command in a notebook cell:

  ```python
  %pip install xgboost
  ```

To install a specific version, replace `<xgboost version>` with the desired version:

```python
  %pip install xgboost==<xgboost version>
```

- **Scala/Java packages**: Install as a [Databricks library](<../18_Compute/libraries/_index.md>) with the Spark Package name `xgboost-linux64`.
