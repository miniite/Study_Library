---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/mlflow_experiment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/mlflow-experiment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read MLflow experiments

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/formats/mlflow-experiment)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to load MLflow experiment run data using Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/mlflow-experiment](https://learn.microsoft.com/en-us/azure/databricks/query/formats/mlflow-experiment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `mlflow-experiment` data source provides a Spark DataFrameReader API for loading MLflow experiment run data into a DataFrame. Azure Databricks users commonly use it to analyze training run results, compare metrics across experiments, and build dashboards on top of experiment history. For more information, see [Organize training runs with MLflow experiments](<../15_Machine_learning/experiments/_index.md>).

## Prerequisites

Reading MLflow experiment run data requires Databricks Runtime 6.0 ML and above.

## Usage

The following examples show how to load and filter MLflow experiment data using the Spark DataFrame API.

### Load data from the notebook experiment

To load data from the current notebook's experiment, call `load()` with no arguments.

#### Python

```python
df = spark.read.format("mlflow-experiment").load()
display(df)
```

#### Scala

```scala
val df = spark.read.format("mlflow-experiment").load()
display(df)
```

### Load data using experiment IDs

To load data from one or more workspace experiments, pass the experiment IDs as a comma-separated string to `load()`.

#### Python

```python
df = spark.read.format("mlflow-experiment").load("3270527066281272")
display(df)
```

#### Scala

```scala
val df = spark.read.format("mlflow-experiment").load("3270527066281272,953590262154175")
display(df)
```

### Load data using an experiment name

To load data by experiment name, resolve the name to an ID using the MLflow client, then pass the ID to `load()`.

#### Python

```python
expId = mlflow.get_experiment_by_name("/Shared/diabetes_experiment/").experiment_id
df = spark.read.format("mlflow-experiment").load(expId)
display(df)
```

#### Scala

```scala
val expId = mlflow.getExperimentByName("/Shared/diabetes_experiment/").get.getExperimentId
val df = spark.read.format("mlflow-experiment").load(expId)
display(df)
```

### Filter data based on metrics and parameters

After loading experiment data, use standard DataFrame filter expressions to query across metrics and parameters.

#### Python

```python
df = spark.read.format("mlflow-experiment").load("3270527066281272")
filtered_df = df.filter("metrics.loss < 0.01 AND params.learning_rate > '0.001'")
display(filtered_df)
```

#### Scala

```scala
val df = spark.read.format("mlflow-experiment").load("3270527066281272")
val filtered_df = df.filter("metrics.loss < 1.85 AND params.num_epochs > '30'")
display(filtered_df)
```

## Output schema

The schema returned by the `mlflow-experiment` data source is fixed regardless of the experiment loaded:

```
root
|-- run_id: string
|-- experiment_id: string
|-- metrics: map
|    |-- key: string
|    |-- value: double
|-- params: map
|    |-- key: string
|    |-- value: string
|-- tags: map
|    |-- key: string
|    |-- value: string
|-- start_time: timestamp
|-- end_time: timestamp
|-- status: string
|-- artifact_uri: string
```

## Additional resources

- [Read OpenSharing shared tables using Apache Spark DataFrames](<opensharing.md>): If your data is shared via Delta Sharing rather than stored in MLflow, use the `deltasharing` format to read shared tables with the same DataFrameReader API.
