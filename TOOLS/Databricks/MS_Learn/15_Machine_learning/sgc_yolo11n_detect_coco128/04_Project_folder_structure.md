---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/04_Project_folder_structure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - Project folder structure

[← Unity Catalog configuration](<03_Unity_Catalog_configuration.md>) · [Dataset preparation →](<05_Dataset_preparation.md>) · section 4/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog volume organization:

```
/Volumes/{catalog}/{schema}/{volume}/
├── data/
│   ├── coco128.yaml                    # Dataset configuration
│   └── coco128/
│       ├── images/
│       │   ├── train2017/              # Original 128 images (from zip)
│       │   ├── train/  val/  test/     # Custom splits (80/24/24)
│       └── labels/
│           ├── train2017/              # Original labels
│           └── train/  val/  test/     # Split labels
│
├── raw_model/
│   └── yolo11n.pt                      # Pretrained YOLO11n weights
│
└── runs/
    └── {task}_{model}_{dataset}_{timestamp}_run_{mlflow_run_id}/
        ├── train/                      # MLflow training outputs
        │   ├── weights/ (best.pt, last.pt)
        │   └── results.csv, confusion_matrix.png
        ├── validation_metrics/         # YOLO validation outputs
        ├── validation_samples/         # Custom evaluation samples
        └── test_samples/               # Test evaluation samples
```

**Run Naming:** `detection_yolo11n_coco128_20260120_143052_run_{mlflow_run_id}`

- Includes task, model, dataset, timestamp, and MLflow run ID for easy identification

## Download pretrained YOLO model

Download YOLO11n pretrained weights to Unity Catalog volume.

> **🔒 Artifact sources:** This notebook downloads the pretrained model and dataset config from public Ultralytics sources, pinned to fixed versions. For production or network-restricted workspaces, stage these artifacts in a Unity Catalog volume or an internal mirror and repoint the **Pretrained Model URL** and **Dataset Config URL** widgets to that location.

```python
# Download pretrained YOLO11n model to Unity Catalog Volume
model_path = f"{project_location}raw_model/yolo11n.pt"
model_url = dbutils.widgets.get("model_source_url")

download_file(model_url, model_path, "YOLO11n model")
print(f"\n[OK] Pretrained model ready at: {model_path}")
```
