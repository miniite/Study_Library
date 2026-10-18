---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking/05_Why_model_training_metrics_and_out"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model development using MLflow - Why model training metrics and outputs may vary

[← Log runs and models to an experiment](<04_Log_runs_and_models_to_an_experime.md>) · [overview ↑](<_index.md>) · section 5/5 of [Track model development using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about MLflow experiments and tracking for agents, LLM applications, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking](https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Many of the algorithms used in ML have a random element, such as sampling or random initial conditions within the algorithm itself. When you train a model using one of these algorithms, the results might not be the same with each run, even if you start the run with the same conditions. Many libraries offer a seeding mechanism to fix the initial conditions for these stochastic elements. However, there may be other sources of variation that are not controlled by seeds. Some algorithms are sensitive to the order of the data, and distributed ML algorithms may also be affected by how the data is partitioned. This variation is not significant and not important in the model development process.

To control variation caused by differences in ordering and partitioning, use the PySpark functions [repartition](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.repartition.html) and [sortWithinPartitions](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.sortWithinPartitions.html).

## MLflow tracking examples

The following notebooks demonstrate how to track model development using MLflow.

- [Tutorial: End-to-end classic ML models on Azure Databricks](<../end_to_end_example.md>)
- [Track Keras model training with MLflow](https://mlflow.org/docs/latest/deep-learning/keras/quickstart/quickstart_keras.html)
