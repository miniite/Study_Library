---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/dl_best_practices/04_Best_practices_for_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for deep learning on Azure Databricks - Best practices for inference

[← Best practices for training deep learning models](<03_Best_practices_for_training_deep_l.md>) · [overview ↑](<_index.md>) · section 4/4 of [Best practices for deep learning on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn best practices for each stage of deep learning model development in Databricks from resource management to model serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains general tips about using models for inference with Azure Databricks.

- To minimize costs, consider both CPUs and inference-optimized GPUs such as the NC T4\_v3-series. There is no clear recommendation, as the best choice depends on model size, data dimensions, and other variables.

- Use [MLflow](<../mlflow/_index.md>) to simplify deployment and model serving. MLflow can log any deep learning model, including custom preprocessing and postprocessing logic. [Models in Unity Catalog](<../manage_model_lifecycle/_index.md>) or models registered in the [Workspace Model Registry](<../workspace_model_registry/_index.md>) can be deployed for batch, streaming, or online inference.

### Online serving

The best option for low-latency serving is online serving behind a REST API. Databricks provides [Model Serving](<../model_serving/_index.md>) for online inference. Model Serving provides a unified interface to deploy, govern, and query AI models and supports serving the following:

- [Custom models](<../custom_models/_index.md>). These are Python models packaged in the MLflow format. Examples include scikit-learn, XGBoost, PyTorch, and Hugging Face transformer models.
- State-of-the-art open models made available by [Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>). These models are curated foundation model architectures that support optimized inference. For example, base models like Meta-Llama-3.3-70B-Instruct, GTE-Large, and Gemma-3-12B are available for immediate use with **pay-per-token** pricing. For workloads that require performance guarantees and fine-tuned model variants, you can deploy them with **provisioned throughput**.
- [External models](<../../12_Unity_Gateway/external_models/_index.md>). These are models that are hosted outside of Databricks. For example, generative AI models like, OpenAI's GPT-4, Anthropic's Claude, and others. Endpoints that serve these models can be centrally governed and customers can establish rate limits and access controls for them.

Alternatively, MLflow provides [APIs](https://mlflow.org/docs/latest/python_api/index.html) for deploying to various managed services for online inference, as well as [APIs for creating Docker containers](https://mlflow.org/docs/latest/cli.html#mlflow-models-build-docker) for custom serving solutions.

Other common managed services for online inference include:

- [Azure Container Instance (ACI)](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-deploy-mlflow-models#deploy-to-azure-container-instance-aci)
- [Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-deploy-mlflow-models#deploy-to-azure-kubernetes-service-aks)
- [MLflow with Azure Machine Learning](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-deploy-mlflow-models#mlflow-with-azure-machine-learning-deployment)

### Batch and streaming inference

Batch and streaming scoring supports high-throughput, low-cost scoring at latencies as low as minutes. For more information, see [Deploy models for batch inference and prediction](<../model_inference.md>).

- If you expect to access data for inference more than once, consider creating a preprocessing job to ETL the data into a Delta Lake table before running the inference job. This way, the cost of ingesting and preparing the data is spread across multiple reads of the data. Separating preprocessing from inference also allows you to select different hardware for each job to optimize cost and performance. For example, you might use CPUs for ETL and GPUs for inference.
- Use [Spark Pandas UDFs](<../../23_Developers/pandas/_index.md>) to scale batch and streaming inference across a cluster.
  - When you log a model from Azure Databricks, MLflow automatically provides inference code to [apply the model as a pandas UDF](<../runs/01_View_run_details.md#code-snippets-for-prediction>).
  - You can also optimize your inference pipeline further, especially for large deep learning models. See the [reference solution for image ETL](<../images_etl_inference.md>) for an example.
