---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sparkdl_xgboost"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/sparkdl-xgboost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training of XGBoost models using sparkdl.xgboost

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/sparkdl-xgboost)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use distributed training for XGBoost models in Databricks using sparkdl.xgboost, including limitations and code examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/sparkdl-xgboost](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/sparkdl-xgboost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Note

`sparkdl.xgboost` is deprecated starting with Databricks Runtime 12.0 ML, and is removed in Databricks Runtime 13.0 ML and above. For information about migrating your workloads to `xgboost.spark`, see [Migration guide for the deprecated `sparkdl.xgboost` module](<xgboost_spark.md#xgboost-migration>).

Databricks Runtime ML includes PySpark estimators based on the Python `xgboost` package, `sparkdl.xgboost.XgboostRegressor` and `sparkdl.xgboost.XgboostClassifier`. You can create an ML pipeline based on these estimators. For more information, see [XGBoost for PySpark Pipeline](https://databricks.github.io/spark-deep-learning/#module-sparkdl.xgboost).

Databricks strongly recommends that `sparkdl.xgboost` users use Databricks Runtime 11.3 LTS ML or above. Previous Databricks Runtime versions are affected by bugs in older versions of `sparkdl.xgboost`.

Note

- The `sparkdl.xgboost` module is deprecated since Databricks Runtime 12.0 ML. Databricks recommends that you migrate your code to use the `xgboost.spark` module instead. See [the migration guide](<xgboost_spark.md#xgboost-migration>).
- The following parameters from the `xgboost` package are not supported: `gpu_id`, `output_margin`, `validate_features`.
- The parameters `sample_weight`, `eval_set`, and `sample_weight_eval_set` are not supported. Instead, use the parameters `weightCol` and `validationIndicatorCol`. See [XGBoost for PySpark Pipeline](https://databricks.github.io/spark-deep-learning/#module-sparkdl.xgboost) for details.
- The parameters `base_margin`, and `base_margin_eval_set` are not supported. Use the parameter `baseMarginCol` instead. See [XGBoost for PySpark Pipeline](https://databricks.github.io/spark-deep-learning/#module-sparkdl.xgboost) for details.
- The parameter `missing` has different semantics from the `xgboost` package. In the `xgboost` package, the zero values in a SciPy sparse matrix are treated as missing values regardless of the value of `missing`. For the PySpark estimators in the `sparkdl` package, zero values in a Spark sparse vector are not treated as missing values unless you set `missing=0`. If you have a sparse training dataset (most feature values are missing), Databricks recommends setting `missing=0` to reduce memory consumption and achieve better performance.

## Distributed training

Databricks Runtime ML supports distributed XGBoost training using the `num_workers` parameter. To use distributed training, create a classifier or regressor and set `num_workers` to a value less than or equal to the total number of Spark task slots on your cluster. To use the all Spark task slots, set `num_workers=sc.defaultParallelism`.

For example:

```python
classifier = XgboostClassifier(num_workers=sc.defaultParallelism)
regressor = XgboostRegressor(num_workers=sc.defaultParallelism)
```

## Limitations of distributed training

- You cannot use `mlflow.xgboost.autolog` with distributed XGBoost.
- You cannot use `baseMarginCol` with distributed XGBoost.
- You cannot use distributed XGBoost on an cluster with autoscaling enabled. See [Enable autoscaling](<../18_Compute/configure/_index.md>) for instructions to disable autoscaling.

## GPU training

Note

Databricks Runtime 11.3 LTS ML includes XGBoost 1.6.1, which does not support GPU clusters with [compute capability](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#compute-capability) 5.2 and below.

Databricks Runtime 9.1 LTS ML and above support GPU clusters for XGBoost training. To use a GPU cluster, set `use_gpu` to `True`.

For example:

```python
classifier = XgboostClassifier(num_workers=N, use_gpu=True)
regressor = XgboostRegressor(num_workers=N, use_gpu=True)
```

## Troubleshooting

During multi-node training, if you encounter a `NCCL failure: remote process exited or there was a network error` message, it typically indicates a problem with network communication among GPUs. This issue arises when NCCL (NVIDIA Collective Communications Library) cannot use certain network interfaces for GPU communication.

To resolve, set the cluster's sparkConf for `spark.executorEnv.NCCL_SOCKET_IFNAME` to `eth`. This essentially sets the environment variable `NCCL_SOCKET_IFNAME` to `eth` for all of the workers in a node.

## Example notebook

This notebook shows the use of the Python package `sparkdl.xgboost` with Spark MLlib. The `sparkdl.xgboost` package is deprecated since Databricks Runtime 12.0 ML.

#### PySpark-XGBoost notebook

[Get notebook](https://docs.databricks.com/notebooks/source/xgboost-pyspark.html)
