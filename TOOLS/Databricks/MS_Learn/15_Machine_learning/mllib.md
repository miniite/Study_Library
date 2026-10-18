---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mllib"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/mllib"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Apache Spark MLlib on Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/mllib)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to train machine learning models using the Apache Spark MLlib Pipelines API in Azure Databricks. Classification, regression, and custom transformer examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/mllib](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/mllib); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides example notebooks showing how to use MLlib on Azure Databricks.

Apache Spark MLlib is the Apache Spark machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, and underlying optimization primitives. For reference information about MLlib features, Azure Databricks recommends the following Apache Spark API references:

- [MLlib Programming Guide](https://spark.apache.org/docs/latest/ml-guide.html)
- [Python API Reference](https://spark.apache.org/docs/latest/api/python/)
- [Scala API Reference](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/ml/index.html)
- [Java API](https://spark.apache.org/docs/latest/api/java/org/apache/spark/ml/package-summary.html)

The `pyspark.ml` package from Apache Spark MLlib is supported on serverless, standard, and dedicated compute.

For information about using Apache Spark MLlib from R, see the [R machine learning](<../22_Apache_Spark/overview.md#r-ml>) documentation.

## Binary classification example notebook

This notebook shows you how to build a binary classification application using the Apache Spark MLlib Pipelines API.

#### Binary classification notebook

[Get notebook](https://docs.databricks.com/notebooks/source/binary-classification.html)

## Decision trees example notebooks

These examples demonstrate various applications of decision trees using the Apache Spark MLlib Pipelines API.

### Decision trees

These notebooks show you how to perform classifications with decision trees.

#### Decision trees for digit recognition notebook

[Get notebook](https://docs.databricks.com/notebooks/source/decision-trees.html)

#### Decision trees for SFO survey notebook

[Get notebook](https://docs.databricks.com/notebooks/source/decision-trees-sfo-airport-survey-example.html)

### GBT regression using MLlib pipelines

This notebook shows you how to use MLlib pipelines to perform a regression using gradient boosted trees to predict bike rental counts (per hour) from information such as day of the week, weather, season, and so on.

#### Bike sharing regression notebook

[Get notebook](https://docs.databricks.com/notebooks/source/gbt-regression.html)

## Advanced Apache Spark MLlib notebook example

This notebook illustrates how to create a custom transformer.

#### Custom transformer notebook

[Get notebook](https://docs.databricks.com/notebooks/source/flat-map-transformer-example.html)
