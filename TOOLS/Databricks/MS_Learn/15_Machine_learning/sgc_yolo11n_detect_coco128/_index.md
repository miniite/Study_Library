---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime

**Learn page, split into 13 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128)

<!-- explainer:start -->
> **From Microsoft Learn** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-yolo11n-detect-coco128.html)

This notebook trains a [YOLO11n](https://docs.ultralytics.com/models/yolo11/) object detection model end to end on [Databricks AI Runtime](<../ai_runtime.md>). You train the model on the [COCO128](https://www.kaggle.com/datasets/ultralytics/coco128) dataset, track the run with [MLflow](<../mlflow/_index.md>), register it to Unity Catalog, and optionally deploy it to a [Model Serving](<../model_serving/_index.md>) endpoint.

The notebook prepares the dataset in [Unity Catalog volumes](<../../06_Data_guides/volumes/_index.md>) and wraps the trained model in a custom [MLflow PyFunc model](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html#creating-custom-pyfunc-models) that takes base64-encoded images and returns bounding boxes, so the same model works over a serving endpoint. It validates the model locally before deploying with the [Databricks SDK](<../../23_Developers/sdk_python/_index.md>) and logging requests to [AI Gateway inference tables](<../../12_Unity_Gateway/inference_tables.md>).

> **⚠️ COCO128 is for demo only** (128 images). The model will overfit. For production, use larger datasets (1K+ images). This workflow scales directly by updating the data paths. See [NuInsSeg](https://github.com/databricks-industry-solutions/cv-playground/tree/main/projects/NuInsSeg) for a real-world example.

**Reference:** [Train and deploy a YOLO vision model on Databricks AI Runtime (serverless GPU)](https://community.databricks.com/t5/technical-blog/train-and-deploy-yolo-vision-model-on-databricks-ai-runtime-air/ba-p/151558) (Databricks Technical Blog)

Note

This example requires the Databricks AI environment version 6 or above.

## Sections (read in order)

1. [Connect to serverless GPU + Environment setup](<01_Connect_to_serverless_GPU_Environm.md>)
2. [Helper functions](<02_Helper_functions.md>)
3. [Unity Catalog configuration](<03_Unity_Catalog_configuration.md>)
4. [Project folder structure](<04_Project_folder_structure.md>)
5. [Dataset preparation](<05_Dataset_preparation.md>)
6. [Dataset splits](<06_Dataset_splits.md>)
7. [MLflow configuration](<07_MLflow_configuration.md>)
8. [Model training](<08_Model_training.md>)
9. [Model evaluations](<09_Model_evaluations.md>)
10. [Deployment checkpoint](<10_Deployment_checkpoint.md>)
11. [Model deployment](<11_Model_deployment.md>)
12. [AI Gateway inference tables](<12_AI_Gateway_inference_tables.md>)
13. [Next steps](<13_Next_steps.md>)
