---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_capabilities/03_Train_ML_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks data science and ML capabilities - Train ML models

[← Prepare and serve features](<02_Prepare_and_serve_features.md>) · [Track and manage experiments →](<04_Track_and_manage_experiments.md>) · section 3/8 of [Azure Databricks data science and ML capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Use Databricks for building, deploying, and monitoring machine learning models at scale across the full ML lifecycle.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has flexible tools for training ML and deep learning models. Pre-configured and customizable environments allow you to use custom ML libraries, and serverless CPU and GPU-accelerated compute resources allow scaling up and scaling out on demand. [Genie Code](<../../11_Genie/ds_agent.md>) provides intelligent AutoML, taking natural language requests and building full multi-notebook workflows for featurization, training, tuning, evaluation, and deployment.

| Category | Features |
| --- | --- |
| Types of ML | Azure Databricks supports all types of ML, including:   - Classic ML: Supervised and unsupervised learning with scikit-learn, XGBoost, LightGBM, Apache Spark MLlib, and other ML frameworks - Deep learning: Neural network training with PyTorch, TensorFlow, and Hugging Face Transformers, including distributed training across multiple GPUs - Hyperparameter tuning: Automated search across algorithm and hyperparameter spaces using tools like [Optuna and Ray](<../automl_hyperparam_tuning.md>)   For AI, see [What is Agent Bricks?](<../../13_Develop_agents/concepts/_index.md>). |
| Compute | - [Serverless compute](<../../18_Compute/serverless.md>) starts instantly for interactive notebooks and scheduled workflows, with automatic scaling and no cluster management. It supports both CPU and GPU-accelerated clusters. - [Classic compute](<../../18_Compute/use_compute.md>) has single-machine and cluster management, for both CPU and GPU workloads. |
| Environments and libraries | - [Serverless compute environments](<../../18_Compute/dependencies/_index.md>) provide base environments that can be fully customized for ML. For serverless GPU compute, the [AI Runtime](<../ai_runtime.md>) provides environments preconfigured for GPU-based training and inference. - For classic compute, the [Databricks Runtime for Machine Learning](<../databricks_runtime_ml.md>) provides pre-configured cluster environments with major ML libraries pre-installed and tested together, for both CPU and GPU-accelerated clusters. |
| AI coding assistants | - [Genie Code](<../../11_Genie/ds_agent.md>) can discover Unity Catalog data, generate ML notebooks, and troubleshoot pipelines. - [Agent skills for AI coding assistants](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/) boosts the performance of third-party coding agents writing code for Azure Databricks. |
