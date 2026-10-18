---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/06_Dataset_splits"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - Dataset splits

[← Dataset preparation](<05_Dataset_preparation.md>) · [MLflow configuration →](<07_MLflow_configuration.md>) · section 6/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Split COCO128 into train (62.5%), val (18.75%), and test (18.75%) sets with reproducible random seed.

```python
# Split dataset into train/val/test with reproducible random seed
source_images_dir = f"{project_location}data/coco128/images/train2017"
source_labels_dir = f"{project_location}data/coco128/labels/train2017"
base_images_dir = f"{project_location}data/coco128/images"
base_labels_dir = f"{project_location}data/coco128/labels"

# Skip if splits already exist (deterministic with seed=42)
train_dir = f"{base_images_dir}/train"
val_dir = f"{base_images_dir}/val"
test_dir = f"{base_images_dir}/test"

if (os.path.isdir(train_dir) and len(os.listdir(train_dir)) > 0
    and os.path.isdir(val_dir) and len(os.listdir(val_dir)) > 0
    and os.path.isdir(test_dir) and len(os.listdir(test_dir)) > 0):
    train_size = len(os.listdir(train_dir))
    val_size = len(os.listdir(val_dir))
    test_size = len(os.listdir(test_dir))
    print(f"[INFO] Splits already exist \u2014 skipping re-split")
else:
    train_size, val_size, test_size = split_dataset(
        source_images_dir=source_images_dir,
        source_labels_dir=source_labels_dir,
        base_images_dir=base_images_dir,
        base_labels_dir=base_labels_dir,
        train_ratio=0.625,  # 62.5%
        val_ratio=0.1875,   # 18.75%
        random_seed=42
    )

print(f"\nSplit summary:")
print(f"  - Train: {train_size} images (62.5%)")
print(f"  - Val: {val_size} images (18.75%)")
print(f"  - Test: {test_size} images (18.75%)")
print(f"  - Random seed: 42")
```

```python
# Update data.yaml to use train/val/test splits
with open(data_yaml_path, 'r') as f:
    yaml_content = yaml.safe_load(f)

# Update paths
yaml_content['train'] = f"{project_location}data/coco128/images/train"
yaml_content['val'] = f"{project_location}data/coco128/images/val"
yaml_content['test'] = f"{project_location}data/coco128/images/test"

# Save updated configuration
with open(data_yaml_path, 'w') as f:
    yaml.dump(yaml_content, f, default_flow_style=False)

print(f"[OK] data.yaml updated with train/val/test splits")
print(f"   Train: {yaml_content['train']}")
print(f"   Val: {yaml_content['val']}")
print(f"   Test: {yaml_content['test']}")
```
