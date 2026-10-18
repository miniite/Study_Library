---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/08_Model_training"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - Model training

[← MLflow configuration](<07_MLflow_configuration.md>) · [Model evaluations →](<09_Model_evaluations.md>) · section 8/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Train YOLO11n with MLflow tracking and register to Unity Catalog.

```python
from datetime import datetime
import uuid

# Close any active MLflow runs
mlflow.end_run()

# Create unique timestamp and temp directory
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
tmp_project_location_unique = f"/tmp/training_results_{uuid.uuid4().hex[:8]}/"
os.makedirs(tmp_project_location_unique, exist_ok=True)

# Model configuration
model_path = f"{project_location}raw_model/yolo11n.pt"
model_task = "detection"     # Task type
model_arch = "yolo11n"       # Model architecture
dataset_name = "coco128"     # Dataset name

# ── GPU-aware batch size ──────────────────────────────────────
# Auto-detect GPU and scale batch_size to available VRAM.
# YOLO11n memory footprint at img_size=640:
#   batch=8  → ~2.5 GB  |  batch=16 → ~4.5 GB  |  batch=32 → ~8 GB
_gpu_name = torch.cuda.get_device_name(0) if torch.cuda.is_available() else "cpu"
_vram_gb = torch.cuda.get_device_properties(0).total_memory / 1e9 if torch.cuda.is_available() else 0

if _vram_gb >= 70:       # H100 (80 GB)
    batch_size = 32
elif _vram_gb >= 20:     # A10G (22.5 GB)
    batch_size = 16
else:                    # Fallback
    batch_size = 8

# Append GPU suffix to model/volume names for registry clarity
if "H100" in _gpu_name:
    gpu_suffix = "_h100"
elif "A10" in _gpu_name:
    gpu_suffix = "_a10"
else:
    gpu_suffix = ""

model_name = dbutils.widgets.get("model_name") + gpu_suffix

print(f"[GPU] {_gpu_name} ({_vram_gb:.0f} GB VRAM) → batch_size={batch_size}")
print(f"   Volume: {catalog_name}.{schema_name}.{volume_name}")
print(f"   Model:  {catalog_name}.{schema_name}.{model_name}")

# ── Training hyperparameters ──────────────────────────────────
# Adjust these based on your dataset size and training goals:
#   - epochs/patience: increase for larger datasets (e.g. epochs=300, patience=50)
#   - learning_rate: lower (0.0001) for fine-tuning, higher (0.01) for scratch
#   - dropout: increase (0.3-0.5) if overfitting, decrease (0.0) for large datasets
#   - weight_decay: standard 0.0005 works for most cases
epochs = 100
learning_rate = 0.001        # Initial learning rate (YOLO lr0)
patience = 5                 # Early stopping patience (epochs without improvement)
dropout = 0.2                # Dropout rate for regularization
weight_decay = 0.0005        # L2 regularization

print(f"\nTraining configuration:")
print(f"  GPU: {_gpu_name} ({_vram_gb:.0f} GB)")
print(f"  Task: {model_task}")
print(f"  Model: {model_arch}")
print(f"  Dataset: {dataset_name}")
print(f"  Weights: {model_path}")
print(f"  Data config: {data_yaml_path}")
print(f"  Output: {tmp_project_location_unique}")
print(f"  Epochs: {epochs}")
print(f"  Batch size: {batch_size} (auto-scaled to GPU)")
print(f"  Learning rate (lr0): {learning_rate}")
print(f"  Patience: {patience}")
print(f"  Dropout: {dropout}")
print(f"  Weight decay: {weight_decay}")
print()

# Initialize and train model
print(f"Loading YOLO model...")
model = YOLO(model_path)

print("Starting training...\n")
results = model.train(
    task="detect",
    batch=batch_size,
    device=0,                # Single GPU for Serverless
    data=data_yaml_path,
    epochs=epochs,
    lr0=learning_rate,       # Initial learning rate
    project=tmp_project_location_unique,
    name=f"run_{timestamp}",
    exist_ok=True,
    fliplr=1,
    flipud=1,
    perspective=0.001,
    degrees=0.45,
    amp=True,
    patience=patience,
    dropout=dropout,
    weight_decay=weight_decay,
    save=True,
    save_period=10
)

# Get MLflow run ID
run_id = mlflow.last_active_run().info.run_id
print(f"\n[OK] Training complete! MLflow Run ID: {run_id}")

# Copy training results to Unity Catalog Volume with enhanced naming
print(f"\n[INFO] Copying training results to Unity Catalog Volume...")
training_run_dir = os.path.join(tmp_project_location_unique, f"run_{timestamp}")

# Enhanced folder naming: {task}_{model}_{dataset}_{datetime}_run_{mlflow_run_id}
organized_run_name = f"{model_task}_{model_arch}_{dataset_name}_{timestamp}_run_{run_id}"
volume_run_dir = os.path.join(project_location, "runs", organized_run_name)

# Create train subfolder for MLflow training outputs
volume_train_dir = os.path.join(volume_run_dir, "train")

if os.path.exists(training_run_dir):
    shutil.copytree(training_run_dir, volume_train_dir, dirs_exist_ok=True)
    print(f"   [OK] Training outputs copied to: {volume_train_dir}")

# Validate model and save outputs to UC Volume
print("\n[INFO] Validating model...")
val_metrics_dir = os.path.join(tmp_project_location_unique, "validation_metrics")
os.makedirs(val_metrics_dir, exist_ok=True)

val_results = model.val(
    project=tmp_project_location_unique,
    name="validation_metrics"
)

# Copy validation metrics to UC Volume (at run level, not in train/)
if os.path.exists(val_metrics_dir):
    volume_val_metrics_dir = os.path.join(volume_run_dir, "validation_metrics")
    shutil.copytree(val_metrics_dir, volume_val_metrics_dir, dirs_exist_ok=True)
    print(f"   [OK] Validation metrics copied to: {volume_val_metrics_dir}")

# Save best model in YOLO native format
print("\n[INFO] Saving best model...")
best_model = YOLO(str(model.trainer.best))
best_model_path = f"/tmp/best_yolo_model_{timestamp}.pt"
best_model.save(best_model_path)
print(f"   Saved to: {best_model_path}")

# Register model to Unity Catalog using model_name widget
registered_model_name = register_yolo_model(
    run_id=run_id,
    model_path=best_model_path,
    catalog_name=catalog_name,
    schema_name=schema_name,
    model_name=model_name,  # Use widget parameter
    signature=signature,
    input_example=input_example,
    data_yaml_path=data_yaml_path
)

print(f"\n[OK] Training complete!")
print(f"\n[Model Details]")
print(f"   - Name: {registered_model_name}")
print(f"   - Run ID: {run_id}")
print(f"   - Location: Unity Catalog Model Registry")
print(f"   - Format: Custom YOLO wrapper (base64 input, bbox output)")
print(f"\n[Training Artifacts]")
print(f"   - Volume location: {volume_run_dir}")
print(f"   - Run name: {organized_run_name}")
print(f"   - Structure: train/, validation_metrics/")
print(f"\n[View Results]")
print(f"   {mlflow.get_tracking_uri()}/#/experiments/{experiment_id}/runs/{run_id}")
```
