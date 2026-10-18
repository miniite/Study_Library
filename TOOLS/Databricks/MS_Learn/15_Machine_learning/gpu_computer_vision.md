---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/gpu_computer_vision"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-computer-vision"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Computer vision

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-computer-vision)

<!-- explainer:start -->
> **From Microsoft Learn** - Train computer vision models on AI Runtime with notebook tutorials and Databricks CLI recipes for image classification, tuning, and object detection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-computer-vision](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/gpu-computer-vision); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

These examples train computer vision models on AI Runtime. They cover image classification, hyperparameter tuning with Ray Tune, and object detection.

| Example | Interface | Description |
| --- | --- | --- |
| [Image classification using convolutional neural network](<sgc_cnn_mnist/_index.md>) | Notebook | This notebook provides a simple example of how to train a 2-D convolution neural network on serverless GPUs for image classification. |
| [CIFAR-10 hyperparameter tuning with Ray Tune](<sgc_ray_tune_cifar10/_index.md>) | Notebook | This notebook runs concurrent fractional-GPU trials for a PyTorch image classifier and uses the asynchronous successive halving algorithm (ASHA) to stop underperforming configurations early. |
| [Object detection using RetinaNet](<sgc_retinanet_image_detection_model_training/_index.md>) | Notebook | This notebook demonstrates how to train an object detection model using RetinaNet on serverless GPU. |
| [Object detection using YOLO11n](<sgc_yolo11n_detect_coco128/_index.md>) | Notebook | This notebook demonstrates how to train a YOLO11n object detection model on the COCO128 dataset using serverless GPU, with MLflow tracking and Model Serving deployment. |
| [ResNet-50 fine-tuning on Imagenette](https://github.com/databricks-solutions/ai-runtime-cookbook/tree/main/ray/train/resnet50-imagenette) | CLI | Use Ray Train to fine-tune ResNet-50 with one distributed data parallel worker per A10 GPU across two nodes and log metrics to MLflow. |
