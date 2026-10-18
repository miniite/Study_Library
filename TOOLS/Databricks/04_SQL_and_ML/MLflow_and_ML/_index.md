---
id: "TOOLS/Databricks/04_SQL_and_ML/MLflow_and_ML"
level: 4
type: "curriculum"
curriculum: "lakehouse"
---

# MLflow and Machine Learning on Databricks

**L4 Advanced** · [↑ Databricks SQL and Machine Learning](<../_index.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** MLflow on Databricks tracks experiments, packages and versions models in the Unity Catalog registry, and serves them, giving a governed path from notebook experiment to production inference.

### 1. The big picture
ML work is messy: many runs, parameters, metrics and artifacts, then a need to promote one model safely. MLflow standardises this lifecycle. Databricks hosts it with managed tracking, autologging, a model registry integrated with Unity Catalog (governance, lineage), model serving endpoints and feature tables, all on the same lakehouse data.

### 2. Core concepts and vocabulary
- **Experiment / run** — a collection of runs; a run logs params, metrics, artifacts, code version.
- **Autologging** — `mlflow.autolog()` captures framework details automatically.
- **Model flavor / signature** — packaging format and input/output schema.
- **Model Registry (Unity Catalog)** — versioned models at `catalog.schema.model` with aliases (e.g. `champion`) and permissions.
- **Alias** — movable label pointing to a version (replaces legacy stages).
- **Feature table / Feature Store** — governed, reusable features with lineage.
- **Model Serving** — managed REST endpoint for real-time inference.
- **Batch inference** — `mlflow.pyfunc.spark_udf` or jobs scoring tables.
- **AutoML** — automated baseline models with generated notebooks.
- **Databricks Runtime for ML** — preinstalled ML libraries, GPUs.

### 3. How it works, step by step
1. Prepare features from Delta tables (optionally registered as feature tables).
2. Train inside an MLflow run: log parameters, metrics, the model and artifacts.
3. Compare runs in the experiment UI by metric.
4. Register the best model to Unity Catalog; a new version is created.
5. Validate (tests, bias checks), then set the alias `champion` on the approved version.
6. Deploy: serving endpoint pointing to the model/alias, or batch scoring job loading `models:/catalog.schema.model@champion`.
7. Monitor drift/quality; retrain and repeat, with lineage from table → features → run → model.

### 4. Worked example
```python
import mlflow, mlflow.sklearn
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_squared_error

mlflow.set_registry_uri("databricks-uc")
mlflow.set_experiment("/Shared/demand_forecast")

X_train, X_test, y_train, y_test = ...      # from a Delta feature table

with mlflow.start_run(run_name="rf_100") as run:
    model = RandomForestRegressor(n_estimators=100, max_depth=8).fit(X_train, y_train)
    rmse = mean_squared_error(y_test, model.predict(X_test)) ** 0.5
    mlflow.log_params({"n_estimators": 100, "max_depth": 8})
    mlflow.log_metric("rmse", rmse)
    sig = mlflow.models.infer_signature(X_train, model.predict(X_train))
    mlflow.sklearn.log_model(model, "model", signature=sig,
                             registered_model_name="main.ml.demand_forecast")

# promote and score
from mlflow import MlflowClient
MlflowClient().set_registered_model_alias("main.ml.demand_forecast", "champion", 3)
scorer = mlflow.pyfunc.spark_udf(spark, "models:/main.ml.demand_forecast@champion")
spark.table("main.gold.features").withColumn("pred", scorer(*feature_cols))
```
Reading it: each run is recorded with params, metric and the model; registration creates a UC model version; the alias lets batch jobs follow `champion` without code changes.

### 5. Under the hood
Tracking stores run metadata in a managed backend and artifacts (model files, plots) in cloud storage. A logged model directory contains `MLmodel` (flavors, signature), environment files (conda/pip requirements) and weights, which makes it reproducible across serving and batch. Unity Catalog adds privileges (EXECUTE, MANAGE), audit and lineage linking training tables to model versions. Serving endpoints are containerised, autoscaling, with optional scale-to-zero; they load the model by version or alias.

### 6. Performance and design implications
- Use distributed training (Spark ML, Horovod, Hugging Face on GPU clusters) only when data/model needs it; single-node is often faster.
- Cache features as Delta tables, not recomputed in training.
- Log input schema/signature to catch serving errors early.
- Batch inference with Spark scales better than endpoint calls for large tables.
- Endpoint cost: scale-to-zero for sporadic traffic; provisioned concurrency for latency.

### 7. Commands and settings you should know
| Command / setting | What it does | When to use |
|---|---|---|
| `mlflow.autolog()` | automatic logging | quick experiments |
| `mlflow.start_run`, `log_param/metric/model` | explicit tracking | controlled runs |
| `mlflow.set_registry_uri("databricks-uc")` | UC registry | governed models |
| `set_registered_model_alias` | promote version | release process |
| `mlflow.pyfunc.spark_udf` | batch scoring | large tables |
| Model Serving endpoints | real-time inference | apps/APIs |
| Feature tables | reusable features | consistency training/serving |

### 8. Trade-offs and decisions
| Choose this when | Avoid / watch out when |
|---|---|
| Batch scoring — daily predictions | Sub-second per-request latency needed |
| Serving endpoint — real-time apps | Occasional bulk scoring (costly always-on) |
| AutoML — baseline fast | Need custom architecture/control |
| UC registry — governance across workspaces | Legacy workspace registry in use (migrate) |

### 9. Common mistakes
- Not logging code/data versions → irreproducible → log tags, table versions.
- Promoting by overwriting files → no lineage → register versions and aliases.
- Training/serving feature mismatch → skew → use feature tables.
- No signature → runtime schema errors → infer signature.
- Using endpoints for bulk scoring → cost and throttling → batch UDF.

### 10. 🎯 Interview kit
**30-second answer:** MLflow tracks runs (params, metrics, artifacts), packages models with signatures, registers versions in Unity Catalog with aliases for promotion, and deploys via Model Serving or batch Spark scoring, with lineage back to the training data.

**Structure a longer answer:** data/features → tracked training → registry and approval → deployment → monitoring and retrain.

**Likely follow-ups:** *Alias vs stage?* *Batch vs real-time?* *Reproducibility?*

**Signals interviewers look for:** lifecycle thinking and governance.

### 11. Check yourself
- [ ] Track a run and register a model in Unity Catalog.
- [ ] Promote via alias and load by alias.
- [ ] Choose batch vs serving for two use cases.
- [ ] List what's needed to reproduce a model.
<!-- explainer:end -->

## References

- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Learning about Machine Learning and Graph Processing in Databricks › Learning about MLflow
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Learning about Machine Learning and Graph Processing in Databricks › Chapter 3: Learning about Machine Learning and Graph Processing in Databricks
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Learning about Machine Learning and Graph Processing in Databricks › Summary
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Learning about Machine Learning and Graph Processing in Databricks › Practicing ML in Databricks
- *Optimizing Databricks Workloads* — Anirudh Kala, Anshul Bhatnagar, Sarthak Sarbahi — Learning about Machine Learning and Graph Processing in Databricks › Learning about ML components in Databricks
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — Governing AI › Large Language Models
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — Machine Learning with Spark ML
- *Practical Lakehouse Architecture* — Gaurav Ashok Thalpati — The Big Picture Designing and Implementing a Lakehouse Platform › MLOps
- *Data Governance with Unity Catalog on Databricks* — Kiran Sreekumar, Karthik Subbarao — M
- *Databricks Certified Associate Developer for Apache Spark* — Saba Shah — What are the Spark use cases › Machine learning applications

