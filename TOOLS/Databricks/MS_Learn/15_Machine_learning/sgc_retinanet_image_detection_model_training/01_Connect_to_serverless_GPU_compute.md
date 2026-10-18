---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_retinanet_image_detection_model_training/01_Connect_to_serverless_GPU_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-retinanet-image-detection-model-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Train a RetinaNet image detection model - Connect to serverless GPU compute

[← overview](<_index.md>) · [Transform images and annotations into model inputs →](<02_Transform_images_and_annotations_i.md>) · section 1/4 of [Train a RetinaNet image detection model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Train a RetinaNet object detection model from scratch with PyTorch and torchvision on AI Runtime (serverless GPU), using a Feature Pyramid Network and focal loss.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-retinanet-image-detection-model-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-retinanet-image-detection-model-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To run this notebook, connect to serverless GPU compute with **1xA10** for single-GPU training or **8xH100** for the distributed section.

1. Click the notebook's compute selector in the top right and select **Serverless GPU**.
2. On the right side, click the environment button.
3. Select **1xA10** or **8xH100** as the **Accelerator**.
4. Select **AI v6** as your environment, then click **Apply**.

## Install required packages

Install pycocotools for COCO dataset utilities and restart the Python environment to load the new package.

```python
%pip install pycocotools
dbutils.library.restartPython()
```

## Configure Unity Catalog paths with widgets

Define widgets to specify the Unity Catalog catalog, schema, and volume where the COCO dataset is stored.

```python
dbutils.widgets.text("uc_catalog", "main")
dbutils.widgets.text("uc_schema", "default")
dbutils.widgets.text("uc_volume", "coco_data")

UC_CATALOG = dbutils.widgets.get("uc_catalog")
UC_SCHEMA = dbutils.widgets.get("uc_schema")
UC_VOLUME = dbutils.widgets.get("uc_volume")

print(f"UC_CATALOG: {UC_CATALOG}")
print(f"UC_SCHEMA: {UC_SCHEMA}")
print(f"UC_VOLUME: {UC_VOLUME}")
```

## Import PyTorch libraries

Import torch and torchvision for building and training the image detection model.

```python
import torch
import torchvision
```

## Import model and dataset classes

Import the RetinaNet model architecture and COCO dataset utilities from torchvision.

```python
import os
from torchvision.models.detection import retinanet_resnet50_fpn_v2

# For this example we will be using a default Dataset from torch
from torchvision.datasets import CocoDetection
```

## Import distributed training utilities

Import PyTorch distributed training modules and the serverless GPU distributed decorator for multi-GPU training.

## Define training hyperparameters and data paths

Configure the data paths, batch size, number of classes, learning rate, and other training parameters. Adjust `BATCH_SIZE` and `NUM_EPOCHS` based on the GPU type and training requirements.

```python
import torch.distributed as dist
from serverless_gpu import distributed

DATA_PATH = f"/Volumes/{UC_CATALOG}/{UC_SCHEMA}/{UC_VOLUME}/"
TRAIN_IMG_PATH = os.path.join(DATA_PATH, "val2017")
TRAIN_ANN_PATH = os.path.join(DATA_PATH, "annotations", "instances_val2017.json")

BATCH_SIZE = 2 # Please use batch size of 8 with H100 for best performance
NUM_CLASSES = 91
LEARNING_RATE = 0.005
MOMENTUM = 0.9
WEIGHT_DECAY = 0.0005
NUM_EPOCHS = 1 # Update num_epochs accordingly
```

## Initialize the RetinaNet model

Create a RetinaNet model with ResNet-50 backbone without pre-trained weights, configured for the number of classes in the COCO dataset.

```python
# Since we are training the model from scratch, we need to initialize weights to None
model = retinanet_resnet50_fpn_v2(weights=None, num_classes=NUM_CLASSES)
```
