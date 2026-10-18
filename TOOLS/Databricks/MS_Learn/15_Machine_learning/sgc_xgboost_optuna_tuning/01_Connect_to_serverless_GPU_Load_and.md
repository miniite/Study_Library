---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_xgboost_optuna_tuning/01_Connect_to_serverless_GPU_Load_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost-optuna-tuning"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune XGBoost classification on GPU with Optuna - Connect to serverless GPU + Load and prepare data

[← overview](<_index.md>) · [Define the Optuna objective function →](<02_Define_the_Optuna_objective_functi.md>) · section 1/4 of [Tune XGBoost classification on GPU with Optuna](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Tune XGBoost classification hyperparameters on a single GPU using AI Runtime (serverless GPU) with Optuna and MLflow tracking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost-optuna-tuning](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost-optuna-tuning); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Connect to serverless GPU

1. Click the **Connect** dropdown in the notebook toolbar.
2. Select **Serverless GPU**.
3. Open the **Environment** side panel.
4. Set **Accelerator** to `1xA10`.
5. Select base environment **AI v6** or above.

## Configure MLflow tracking

Following the Databricks MLflow end-to-end example pattern, this notebook tracks Optuna tuning runs and the final XGBoost model with MLflow. Each tuning trial is logged as a nested run, and the final model is logged as a deployable MLflow model artifact.

```python
import mlflow
from mlflow.models import infer_signature
import xgboost as xgb

mlflow.xgboost.autolog(log_models=False)
print("MLflow XGBoost autologging enabled for parameters and metrics.")
```

We use the Breast Cancer Wisconsin dataset from scikit-learn, a binary classification task with 30 numerical features and 569 samples.

```python
import numpy as np
import pandas as pd
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
import xgboost as xgb

# Load dataset as a DataFrame so the logged MLflow model keeps feature names
data = load_breast_cancer(as_frame=True)
X = data.data
y = data.target

# Hold out a test set used only for the final evaluation, then split the remainder
# into train and validation sets. Tuning uses the validation set, so hyperparameters
# are never selected on the data used to report the final metrics.
X_trainval_df, X_test_df, y_trainval, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
X_train_df, X_val_df, y_train, y_val = train_test_split(
    X_trainval_df, y_trainval, test_size=0.25, random_state=42, stratify=y_trainval
)

# Convert to XGBoost DMatrix format for efficient training
dtrain = xgb.DMatrix(X_train_df, label=y_train)
dval = xgb.DMatrix(X_val_df, label=y_val)
dtest = xgb.DMatrix(X_test_df, label=y_test)

print(f"Train: {X_train_df.shape[0]}, Validation: {X_val_df.shape[0]}, Test: {X_test_df.shape[0]}")
print(f"Features: {X_train_df.shape[1]}")
print(f"Classes: {np.unique(y)}")
display(X_train_df.head())
```
