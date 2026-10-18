---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/01_Connect_to_serverless_GPU_Environm"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - Connect to serverless GPU + Environment setup

[← overview](<_index.md>) · [Helper functions →](<02_Helper_functions.md>) · section 1/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Connect to serverless GPU

1. Click **Serverless GPU** (top-right connect button).
2. Open the ![Environment icon.](<../../_media/slidersicon_6a6c6b_48efa1.svg>) **Environment** panel in the right sidebar, then:
   - Set **Accelerator**: **A10** (cost-efficient) or **H100** (faster).
   - Set **Base environment**: **`AI v6`** (check the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five-gpu) for updates).
   - Click **Apply**.

AI v6 pre-bundles `mlflow>=3` (skinny), `nvidia-ml-py`, `threadpoolctl`, `torch`, and `ultralytics`, so no extra installation is needed. If Model Serving fails on skinny MLflow, re-add `%pip install mlflow`; the Package Verification cell flags this.

Configure the Python environment for YOLO training on serverless GPU.

```python
# ============================================================
# PACKAGE VERIFICATION
# ============================================================

# AI v6 pre-bundles mlflow>=3, nvidia-ml-py, threadpoolctl, torch, and
# ultralytics (see top cell), so no packages need to be installed.

import sys
import importlib.metadata

print("Checking required packages...\n")

missing_packages = []
installed_packages = {}

# Check each required package using importlib.metadata
# Check mlflow (full install) or mlflow-skinny (AI v6 pre-bundled) — either satisfies mlflow>=3.0
_mlflow_found = False
for _pkg in ['mlflow', 'mlflow-skinny']:
    try:
        _ver = importlib.metadata.version(_pkg)
        installed_packages['mlflow'] = _ver
        print(f"✓ mlflow ({_pkg}): {_ver}")
        _mlflow_found = True
        break
    except importlib.metadata.PackageNotFoundError:
        pass
if not _mlflow_found:
    missing_packages.append('mlflow>=3.0')
    print("✗ mlflow: NOT INSTALLED")

packages_to_check = [
    ('ultralytics', 'ultralytics==8.3.204'),
    ('opencv-python', 'opencv-python (provides cv2)'),
    ('nvidia-ml-py', 'nvidia-ml-py==13.580.82'),
    ('threadpoolctl', 'threadpoolctl==3.1.0')
]

for package_name, package_spec in packages_to_check:
    try:
        version = importlib.metadata.version(package_name)
        installed_packages[package_name] = version
        print(f"✓ {package_name}: {version}")
    except importlib.metadata.PackageNotFoundError:
        missing_packages.append(package_spec)
        print(f"✗ {package_name}: NOT INSTALLED")

print("\n" + "="*60)
if missing_packages:
    print("[ACTION REQUIRED] Missing packages detected!")
    print("\nInstall missing packages and restart kernel.")
    for pkg in missing_packages:
        print(f"   - {pkg}")
else:
    print("[OK] All required packages are installed!")
    print(f"   Python version: {sys.version.split()[0]}")
print("="*60)

# --- AI v6 environment probe (added for v6 validation) ---
import torch
print("\n--- AI v6 environment probe ---")
print("torch:", torch.__version__, "| CUDA available:", torch.cuda.is_available())
try:
    print("GPU:", torch.cuda.get_device_name(0))
except Exception as e:
    print("GPU: (could not query)", e)
_dists = {d.metadata['Name'].lower() for d in importlib.metadata.distributions()}
print("mlflow-skinny present:", "mlflow-skinny" in _dists, "| full mlflow present:", "mlflow" in _dists)
try:
    import mlflow.deployments, mlflow.models  # serving/registration path (the skinny risk)
    print("[OK] mlflow.deployments + mlflow.models importable -> Model Serving step should work")
except Exception as e:
    print("[WARN] mlflow serving API import FAILED on skinny -> re-add `%pip install mlflow`:", e)
```

```python
# Note: You may see a FutureWarning about pynvml being deprecated.
# This is expected - PyTorch internally imports pynvml, but we have
# the correct nvidia-ml-py package installed. The warning is harmless.

import os
import pandas as pd
import torch
import mlflow
import uuid

# Set Ultralytics config directory to a unique writable location
config_dir = f'/tmp/yolo_config_{uuid.uuid4().hex[:8]}'
os.environ['YOLO_CONFIG_DIR'] = config_dir
os.makedirs(config_dir, exist_ok=True)

from ultralytics import YOLO, settings
from mlflow.types.schema import Schema, ColSpec
from mlflow.models.signature import ModelSignature

print("[OK] All libraries imported successfully")
```
