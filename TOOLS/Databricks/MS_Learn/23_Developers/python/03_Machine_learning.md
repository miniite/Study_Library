---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python/03_Machine_learning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/languages/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for Python developers - Machine learning

[← Python APIs](<02_Python_APIs.md>) · [IDEs, developer tools, and SDKs →](<04_IDEs_developer_tools_and_SDKs.md>) · section 3/5 of [Azure Databricks for Python developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about developing notebooks and jobs in Azure Databricks using the Python language. This article provides links to tutorials and key references and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/languages/python](https://learn.microsoft.com/en-us/azure/databricks/languages/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks supports a wide variety of machine learning (ML) workloads, including traditional ML on tabular data, deep learning for computer vision and natural language processing, recommendation systems, graph analytics, and more. For general information about machine learning on Databricks, see [Machine learning on Azure Databricks](<../../15_Machine_learning/machine_learning.md>).

For ML algorithms, you can use pre-installed libraries in Databricks Runtime for Machine Learning, which includes popular Python tools such as scikit-learn, TensorFlow, Keras, PyTorch, Apache Spark MLlib, and XGBoost. You can also [install custom libraries](<../../18_Compute/libraries/_index.md>).

For machine learning operations (MLOps), Azure Databricks provides a managed service for the open source library MLflow. With [MLflow Tracking](<../../15_Machine_learning/tracking/_index.md>) you can record model development and save models in reusable formats. You can use the [MLflow Model Registry](<../../15_Machine_learning/manage_model_lifecycle/_index.md>) to manage and automate the promotion of models towards production. [Jobs](<../../07_Data_Engineering/jobs.md>) and [Model Serving](<../../15_Machine_learning/model_serving/_index.md>) allow hosting models as batch and streaming jobs and as REST endpoints. For more information and examples, see the [MLflow on Databricks](<../../15_Machine_learning/mlflow/_index.md>) or the [MLflow Python API docs](https://mlflow.org/docs/latest/python_api/index.html).

To get started with common machine learning workloads, see the following pages:

- Training scikit-learn and tracking with MLflow: [10-minute tutorial: machine learning on Databricks with scikit-learn](<../../15_Machine_learning/end_to_end_example.md>)
- Training deep learning models: [Deep learning](<../../15_Machine_learning/deep_learning.md>)
- Hyperparameter tuning: [Hyperparameter tuning with Optuna](<../../15_Machine_learning/optuna.md>)
- Graph analytics: [How to use GraphFrames on Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/integrations/graphframes/)
