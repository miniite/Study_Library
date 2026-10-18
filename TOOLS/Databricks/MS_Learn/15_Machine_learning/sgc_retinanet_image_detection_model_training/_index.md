---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_retinanet_image_detection_model_training"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-retinanet-image-detection-model-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train a RetinaNet image detection model

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-retinanet-image-detection-model-training)

<!-- explainer:start -->
> **From Microsoft Learn** - Train a RetinaNet object detection model from scratch with PyTorch and torchvision on AI Runtime (serverless GPU), using a Feature Pyramid Network and focal loss.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-retinanet-image-detection-model-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-retinanet-image-detection-model-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-retinanet-image-detection-model-training.html)

Train a RetinaNet object detection model from scratch on AI Runtime using PyTorch and torchvision. RetinaNet is a single-stage object detection model that uses a Feature Pyramid Network (FPN) and focal loss to handle class imbalance.

The notebook covers:

- Loading and transforming the COCO dataset for object detection
- Training a RetinaNet model with ResNet-50 backbone on a single GPU
- Scaling training across multiple GPUs using Distributed Data Parallel (DDP)
- Logging training metrics with MLflow

Note

This example requires the Databricks AI environment version 5 or above.

## Sections (read in order)

1. [Connect to serverless GPU compute](<01_Connect_to_serverless_GPU_compute.md>)
2. [Transform images and annotations into model inputs](<02_Transform_images_and_annotations_i.md>)
3. [Train the model on a single GPU](<03_Train_the_model_on_a_single_GPU.md>)
4. [Train with distributed data parallel (DDP)](<04_Train_with_distributed_data_parall.md>)
