---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_xgboost_optuna_tuning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost-optuna-tuning"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune XGBoost classification on GPU with Optuna

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost-optuna-tuning)

<!-- explainer:start -->
> **From Microsoft Learn** - Tune XGBoost classification hyperparameters on a single GPU using AI Runtime (serverless GPU) with Optuna and MLflow tracking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost-optuna-tuning](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-xgboost-optuna-tuning); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-xgboost-optuna-tuning.html)

This notebook demonstrates hyperparameter optimization for an XGBoost classification model on a single GPU using [Optuna](https://optuna.readthedocs.io/) and Databricks AI Runtime.

Note

This example requires the Databricks AI environment version 6 or above.

## Sections (read in order)

1. [Connect to serverless GPU + Load and prepare data](<01_Connect_to_serverless_GPU_Load_and.md>)
2. [Define the Optuna objective function](<02_Define_the_Optuna_objective_functi.md>)
3. [Run hyperparameter optimization](<03_Run_hyperparameter_optimization.md>)
4. [Train final model with best parameters](<04_Train_final_model_with_best_parame.md>)
