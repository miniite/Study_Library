---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/ml_get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/ml-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started: Build your first machine learning model on Databricks

**Learn page, split into 4 sections** · `get-started` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/ml-get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to build a simple machine learning classification model on Databricks using the scikit-learn library with Optuna.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/ml-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/ml-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/getting-started/get-started-machine-learning.html)

This example notebook illustrates how to train a machine learning classification model on Databricks. Databricks Runtime for Machine Learning comes with many libraries pre-installed, including scikit-learn for training and pre-processing algorithms, MLflow to track the model development process, and Optuna to scale hyperparameter tuning.

In this notebook, you create a classification model to predict whether a wine is considered "high-quality". The dataset consists of 11 features of different wines (for example, alcohol content, acidity, and residual sugar) and a quality ranking between 1 to 10.

This tutorial covers:

- Part 1: Train a classification model with MLflow tracking
- Part 2: Hyperparameter tuning to improve model performance
- Part 3: Save results and models to Unity Catalog
- Part 4: Deploy the model

For more details on productionizing machine learning on Databricks including model lifecycle management and model inference, see the [ML End to End Example](<../../15_Machine_learning/end_to_end_example.md>).

The dataset is available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality) and is presented in [*Modeling wine preferences by data mining from physicochemical properties*](https://www.sciencedirect.com/science/article/pii/S0167923609001377?via%3Dihub) [Cortez et al., 2009].

### Requirements

- Cluster running Databricks Runtime 17.3 LTS ML or above. If you are running Databricks Runtime 16.4 LTS ML or below, see [Tutorial: Build your first machine learning model on Databricks (Hyperopt)](https://learn.microsoft.com/en-us/azure/databricks/getting-started/ml-get-started-hyperopt).

## Sections (read in order)

1. [Setup](<01_Setup.md>)
2. [Part 1. Train a classification model](<02_Part_1_Train_a_classification_mode.md>)
3. [Part 2. Hyperparameter tuning](<03_Part_2_Hyperparameter_tuning.md>)
4. [Part 4. Deploy model](<04_Part_4_Deploy_model.md>)
