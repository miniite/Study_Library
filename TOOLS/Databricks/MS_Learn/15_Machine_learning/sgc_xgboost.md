---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_xgboost"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train XGBoost model on a single GPU

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost)

<!-- explainer:start -->
> **From Microsoft Learn** - Train XGBoost regression model on a single GPU using AI Runtime (serverless GPU) with GPU-accelerated training and Unity Catalog model checkpointing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-xgboost.html)

Train an XGBoost regression model on a single GPU using AI Runtime. GPU acceleration significantly speeds up model training compared to CPU-based training, especially for large datasets.

Key concepts covered:

- **GPU-accelerated training**: Uses XGBoost's `hist` tree method with CUDA device for faster training
- **Model checkpointing**: Saves model state periodically to Unity Catalog volumes for recovery and incremental training
- **California Housing dataset**: A regression task predicting median house values

For more information, see [XGBoost GPU Support](https://xgboost.readthedocs.io/en/stable/gpu/index.html) and [Unity Catalog volumes](https://docs.databricks.com/en/connect/unity-catalog/volumes.html).

Note

This example requires the Databricks AI environment version 6 or above.

## Connect to serverless GPU compute

Click the **Connect** dropdown and select **Serverless GPU**. Open the **Environment** side panel, set **Accelerator** to **1xA10**, and select **AI v6**.

## Configure Unity Catalog checkpoint location

Define the Unity Catalog volume location where model checkpoints will be saved. The notebook uses query parameters to configure the catalog, schema, volume, and model name.

```python
# You must have `USE CATALOG` privileges on the catalog, and you must have `USE SCHEMA` privileges on the schema.
# If necessary, change the catalog and schema name here.
dbutils.widgets.text("uc_catalog", "main")
dbutils.widgets.text("uc_schema", "default")
dbutils.widgets.text("uc_model_name", "custom_transformer")
dbutils.widgets.text("uc_volume", "checkpoints")

UC_CATALOG = dbutils.widgets.get("uc_catalog")
UC_SCHEMA = dbutils.widgets.get("uc_schema")
UC_VOLUME = dbutils.widgets.get("uc_volume")
MODEL_NAME = dbutils.widgets.get("uc_model_name")
CHECKPOINT_PATH = f"/Volumes/{UC_CATALOG}/{UC_SCHEMA}/{UC_VOLUME}/{MODEL_NAME}"
CHECKPOINT_PREFIX = "checkpoint"

print(f"UC_CATALOG: {UC_CATALOG}")
print(f"UC_SCHEMA: {UC_SCHEMA}")
print(f"UC_VOLUME: {UC_VOLUME}")
print(f"CHECKPOINT_PATH: {CHECKPOINT_PATH}")
```

Create a checkpoint callback that saves the model state every 50 boosting rounds to the Unity Catalog volume. This enables recovery from failures and incremental training.

```python
import os
from xgboost.callback import TrainingCheckPoint

# Create the UC Volume where the checkpoint will be saved if it doesn't exist already
os.makedirs(CHECKPOINT_PATH, exist_ok=True)

# Create a callback to checkpoint to a UC volume
checkpoint_cb = TrainingCheckPoint(
    directory=CHECKPOINT_PATH,
    name=CHECKPOINT_PREFIX,
    interval=50,         # save every 50 boosting rounds
)
```

## Train XGBoost model on a single GPU

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-xgboost.html)

Load the California Housing dataset, configure XGBoost for GPU training, and train a regression model. The model predicts median house values using features like location, number of rooms, and population density.

```python
import xgboost as xgb
from sklearn.datasets import fetch_california_housing
from sklearn.model_selection import train_test_split
from sklearn.metrics import root_mean_squared_error

# Load California Housing dataset
X, y = fetch_california_housing(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Convert to DMatrix
dtrain = xgb.DMatrix(X_train, label=y_train)
dtest = xgb.DMatrix(X_test, label=y_test)

# GPU training parameters for regression
params = {
    "tree_method": "hist",        # Use GPU histogram
    "device": "cuda",
    "objective": "reg:squarederror",  # Regression objective
    "eval_metric": "rmse",            # Root Mean Squared Error
    "max_depth": 6,
    "learning_rate": 0.1,
}

# Train the model
bst = xgb.train(
    params=params,
    dtrain=dtrain,
    num_boost_round=200,
    evals=[(dtest, "eval"), (dtrain, "train")],
    verbose_eval=10,
    callbacks=[checkpoint_cb]
)

# Predict
y_pred = bst.predict(dtest)

# Evaluate
rmse = root_mean_squared_error(y_test, y_pred)
print(f"✅ RMSE on test set: {rmse:.4f}")
```

## Load model from checkpoint and evaluate

Load a previously saved checkpoint from the 150th boosting round and evaluate its performance. This demonstrates how to resume training or use intermediate model states.

```python
# Take sample checkpoint from 150th step
checkpoint = f"{CHECKPOINT_PATH}/{CHECKPOINT_PREFIX}_150.ubj"

# Load the model from a checkpoint
bst = xgb.Booster()
bst.load_model(checkpoint)

dtest = xgb.DMatrix(X_test)
y_pred = bst.predict(dtest)

# Evaluate
rmse = root_mean_squared_error(y_test, y_pred)
print(f"✅ RMSE on test set: {rmse:.4f}")
```

## Next steps

- [XGBoost GPU Support documentation](https://xgboost.readthedocs.io/en/stable/gpu/index.html)
- [Best practices for Serverless GPU compute](<tracking_observability/_index.md>)
- [Troubleshoot issues on serverless GPU compute](<guides.md>)
- [Multi-GPU and multi-node distributed training](<gpu_distributed_training.md>)
- [Unity Catalog volumes](https://docs.databricks.com/en/connect/unity-catalog/volumes.html)

## Example notebook

#### Train XGBoost model on a single GPU

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-xgboost.html)
