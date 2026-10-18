---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/transform/03_Use_MLflow_models_in_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/transform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data with pipelines - Use MLflow models in pipelines

[← Stream-static joins](<02_Stream_static_joins.md>) · [Retain manual deletes or updates →](<04_Retain_manual_deletes_or_updates.md>) · section 3/4 of [Transform data with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Declare transformations in Lakeflow pipelines with Apache Spark operations, UDFs, and MLflow models, including stream-static joins and incremental aggregations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/transform](https://learn.microsoft.com/en-us/azure/databricks/ldp/transform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

To use MLflow models in a Unity Catalog-enabled pipeline, your pipeline must be configured to use the `preview` channel. To use the `current` channel, you must configure your pipeline to publish to the Hive metastore.

You can use MLflow-trained models in pipelines. MLflow models are treated as transformations in Azure Databricks, meaning they act upon a Spark DataFrame input and return results as a Spark DataFrame. Because pipelines define datasets against DataFrames, you can convert Apache Spark workloads that use MLflow into pipelines with just a few lines of code. For more on MLflow, see [MLflow on Databricks](<../../15_Machine_learning/mlflow/_index.md>).

If you already have a Python script calling an MLflow model, you can adapt this code to a pipeline by using the `@dp.table` or `@dp.materialized_view` decorator and ensuring functions are defined to return transformation results. Pipelines do not install MLflow by default, so confirm that you have installed the MLFlow libraries with `%pip install mlflow` and have imported `mlflow` and `dp` at the top of your source. For an introduction to pipeline syntax, see [Develop pipeline code with Python](<../python_dev/_index.md>).

To use MLflow models in pipelines, complete the following steps:

1. Obtain the run ID and model name of the MLflow model. The run ID and model name are used to construct the URI of the MLflow model.
2. Use the URI to define a Spark UDF to load the MLflow model.
3. Call the UDF in your table definitions to use the MLflow model.

The following example shows the basic syntax for this pattern:

```python
%pip install mlflow==2.20.2

from pyspark import pipelines as dp
import mlflow

run_id= "<mlflow-run-id>"
model_name = "<the-model-name-in-run>"
model_uri = f"runs:/{run_id}/{model_name}"
loaded_model_udf = mlflow.pyfunc.spark_udf(spark, model_uri=model_uri)

@dp.materialized_view
def model_predictions():
  return (
    spark.read.table(<input-data>)
    .withColumn("prediction", loaded_model_udf(<model-features>))
  )
```

As a complete example, the following code defines a Spark UDF named `loaded_model_udf` that loads an MLflow model trained on loan risk data. The data columns used to make the prediction are passed as an argument to the UDF. The table `loan_risk_predictions` calculates predictions for each row in `loan_risk_input_data`.

```python
%pip install mlflow==2.20.2

from pyspark import pipelines as dp
import mlflow
from pyspark.sql.functions import struct

run_id = "mlflow_run_id"
model_name = "the_model_name_in_run"
model_uri = f"runs:/{run_id}/{model_name}"
loaded_model_udf = mlflow.pyfunc.spark_udf(spark, model_uri=model_uri)

categoricals = ["term", "home_ownership", "purpose",
  "addr_state","verification_status","application_type"]

numerics = ["loan_amnt", "emp_length", "annual_inc", "dti", "delinq_2yrs",
  "revol_util", "total_acc", "credit_length_in_years"]

features = categoricals + numerics

@dp.materialized_view(
  comment="GBT ML predictions of loan risk",
  table_properties={
    "quality": "gold"
  }
)
def loan_risk_predictions():
  return (
    spark.read.table("loan_risk_input_data")
    .withColumn('predictions', loaded_model_udf(struct(features)))
  )
```
