---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_tabfm"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-tabfm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# TabFM: zero-shot tabular foundation model

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-tabfm)

<!-- explainer:start -->
> **From Microsoft Learn** - Run zero-shot classification and regression with Google's TabFM tabular foundation model on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-tabfm](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-tabfm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-tabfm.html)

[TabFM](https://huggingface.co/google/tabfm-1.0.0-pytorch) is a Google Research foundation model for tabular data. It uses in-context learning, where training rows are passed as context and predictions are made in a single forward pass, with no fine-tuning, hyperparameter search, or dataset-specific training required. It supports binary and multi-class classification (up to 10 classes) and regression on tables with mixed numerical and categorical columns.

This notebook runs zero-shot classification on the breast cancer dataset and zero-shot regression on the diabetes dataset.

Note

This example requires the Databricks AI environment version 6 or above.

## Connect to serverless GPU compute

Click the **Connect** dropdown and select **Serverless GPU**. Open the **Environment** side panel, set **Accelerator** to **1xH100**, and select **AI v6**.

## Requirements

- Internet access to download the model weights from the Hugging Face Hub on the first run.
- A Hugging Face read token stored as a [Databricks secret](<../26_Security_compliance/secrets/_index.md>). Set the `hf_secret_scope` and `hf_secret_key` widgets in the authentication step to your secret's scope and key.
- The model weights are licensed under the [TabFM Non-Commercial License v1.0](https://huggingface.co/google/tabfm-1.0.0-pytorch/blob/main/LICENSE).
- This notebook includes source code from tabfm-1.0.0-pytorch, Copyright Google Research, which is licensed under the Apache 2.0 license.

TabFM is pre-installed in the Databricks AI environment version 6, so no additional installation is required.

## Import libraries

Import PyTorch, the scikit-learn dataset loaders and metrics, and `TabFMClassifier` / `TabFMRegressor` from the `tabfm` package, then verify GPU availability.

```python
import numpy as np
import pandas as pd
import torch

from sklearn.datasets import load_breast_cancer, load_diabetes
from sklearn.metrics import accuracy_score, roc_auc_score, mean_squared_error, r2_score
from sklearn.model_selection import train_test_split

from tabfm import TabFMClassifier, TabFMRegressor, tabfm_v1_0_0_pytorch as tabfm_v1_0_0

print(f"Torch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
if torch.cuda.is_available():
    print(f"GPU: {torch.cuda.get_device_name(0)}")
```

## Authenticate with Hugging Face

Set the `hf_secret_scope` and `hf_secret_key` widgets to the Databricks secret scope and key that store your Hugging Face read token, then log in so the Hub client can authenticate downloads.

```python
from huggingface_hub import login

# Set these widgets to the Databricks secret scope and key that hold your Hugging Face read token.
dbutils.widgets.text("hf_secret_scope", "", "Hugging Face secret scope")
dbutils.widgets.text("hf_secret_key", "hf_token", "Hugging Face secret key")

hf_token = dbutils.secrets.get(
    scope=dbutils.widgets.get("hf_secret_scope"),
    key=dbutils.widgets.get("hf_secret_key"),
)
login(token=hf_token)
```

## Zero-shot classification

Run zero-shot classification on the [breast cancer dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html) (569 samples, 30 numeric features). A categorical `radius_band` column derived from `mean radius` is added so the input table mixes numerical and categorical types. TabFM passes training rows as context and predicts test labels in a single forward pass.

### Load and split the classification dataset

Load the breast cancer dataset, add a derived categorical `radius_band` feature, and split it 80% train / 20% test with stratification on the target.

```python
breast = load_breast_cancer(as_frame=True)
clf_df = breast.frame.copy()
clf_df["radius_band"] = pd.qcut(
    clf_df["mean radius"],
    q=4,
    labels=["small", "medium", "large", "xlarge"],
).astype(str)

X_clf = clf_df.drop(columns=["target"])
y_clf = clf_df["target"]

X_train_clf, X_test_clf, y_train_clf, y_test_clf = train_test_split(
    X_clf,
    y_clf,
    test_size=0.2,
    random_state=42,
    stratify=y_clf,
)

display(X_train_clf.head(5))
print({
    "train_rows": len(X_train_clf),
    "test_rows": len(X_test_clf),
    "feature_count": X_train_clf.shape[1],
})
```

### Fit and predict

Load the classification model weights, pass all training rows as in-context examples, and predict class labels and probabilities for the test set. Report accuracy and ROC-AUC.

```python
tabfm_clf_model = tabfm_v1_0_0.load(model_type="classification")
tabfm_clf = TabFMClassifier(model=tabfm_clf_model)
```

```python
tabfm_clf.fit(X_train_clf, y_train_clf)
clf_pred_proba = np.asarray(tabfm_clf.predict_proba(X_test_clf))
clf_pred = (clf_pred_proba[:, 1] >= 0.5).astype(int)

clf_results = pd.DataFrame({
    "actual": y_test_clf.reset_index(drop=True),
    "predicted": clf_pred.astype(int),
    "positive_class_probability": clf_pred_proba[:, 1],
})

accuracy = accuracy_score(y_test_clf, clf_pred)
roc_auc = roc_auc_score(y_test_clf, clf_pred_proba[:, 1])

print({
    "accuracy": round(float(accuracy), 4),
    "roc_auc": round(float(roc_auc), 4),
})
display(clf_results.head(10))
```

## Zero-shot regression

Run zero-shot regression on the [diabetes dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_diabetes.html) (442 samples, 10 numeric features). A categorical `bmi_band` column is added. TabFM predicts a continuous disease progression score for each test sample.

### Load and split the regression dataset

Load the diabetes dataset, add a derived categorical `bmi_band` feature, and split it 80% train / 20% test.

```python
diabetes = load_diabetes(as_frame=True)
reg_df = diabetes.frame.copy()
reg_df["bmi_band"] = pd.qcut(
    reg_df["bmi"],
    q=4,
    labels=["low", "mid_low", "mid_high", "high"],
).astype(str)

X_reg = reg_df.drop(columns=["target"])
y_reg = reg_df["target"]

X_train_reg, X_test_reg, y_train_reg, y_test_reg = train_test_split(
    X_reg,
    y_reg,
    test_size=0.2,
    random_state=42,
)

display(X_train_reg.head(5))
print({
    "train_rows": len(X_train_reg),
    "test_rows": len(X_test_reg),
    "feature_count": X_train_reg.shape[1],
})
```

### Fit and predict

Load the regression model weights, pass all training rows as in-context examples, and predict continuous scores for the test set. Report RMSE and R².

```python
tabfm_reg_model = tabfm_v1_0_0.load(model_type="regression")
tabfm_reg = TabFMRegressor(model=tabfm_reg_model)
```

```python
tabfm_reg.fit(X_train_reg, y_train_reg)
reg_pred = np.asarray(tabfm_reg.predict(X_test_reg)).reshape(-1)

rmse = np.sqrt(mean_squared_error(y_test_reg, reg_pred))
r2 = r2_score(y_test_reg, reg_pred)

reg_results = pd.DataFrame({
    "actual": y_test_reg.reset_index(drop=True),
    "predicted": reg_pred,
})
reg_results["absolute_error"] = (reg_results["actual"] - reg_results["predicted"]).abs()

print({
    "rmse": round(float(rmse), 4),
    "r2": round(float(r2), 4),
})
display(reg_results.head(10))
```

## Next steps

To adapt this notebook to another dataset, load a pandas DataFrame, separate the target column, leave categorical columns as strings, split into train and test sets, and swap in `TabFMClassifier` or `TabFMRegressor`. Because TabFM passes training rows as in-context examples, memory usage scales with training-set size, so start with a representative sample for large tables, and keep classification targets at 10 or fewer classes.

- [TabFM model card](https://huggingface.co/google/tabfm-1.0.0-pytorch)
- [Best practices for Serverless GPU compute](<tracking_observability/_index.md>)
- [Troubleshoot issues on serverless GPU compute](<guides.md>)
- [Classic machine learning on serverless GPU](<gpu_classic_ml.md>)
- [AI Runtime example notebooks](<examples.md>)

## Example notebook

#### TabFM: zero-shot tabular foundation model

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-tabfm.html)
