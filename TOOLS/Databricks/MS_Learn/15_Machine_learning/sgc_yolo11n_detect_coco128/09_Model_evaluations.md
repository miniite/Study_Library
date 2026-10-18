---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/09_Model_evaluations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - Model evaluations

[← Model training](<08_Model_training.md>) · [Deployment checkpoint →](<10_Deployment_checkpoint.md>) · section 9/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Split Evaluation (Native YOLO):** Assess model accuracy using file paths from UC Volume. Validates model quality on validation/test sets.

**Local Serving Test (MLflow PyFunc):** Validate production serving format using base64-encoded images. Ensures endpoint compatibility before deployment.

### Split evaluation

Evaluate model performance on validation and test sets before deployment.

```python
# Load model from MLflow and evaluate on validation set
model_uri = f"runs:/{run_id}/model"
model_path = mlflow.artifacts.download_artifacts(model_uri)

# Find the .pt file
import glob as glob_module
pt_files = glob_module.glob(f"{model_path}/**/*.pt", recursive=True)
if pt_files:
    loaded_model = YOLO(pt_files[0], task='detect')
    print(f"[OK] Model loaded from MLflow\n")

    # Evaluate on validation set
    val_image_dir = f"{project_location}data/coco128/images/val"
    val_output_dir = os.path.join(volume_run_dir, "validation_samples")

    evaluate_model_on_split(
        model=loaded_model,
        image_dir=val_image_dir,
        split_name="validation",
        output_dir=val_output_dir,
        run_id=run_id,
        registered_model_name=registered_model_name,
        organized_run_name=organized_run_name,
        num_samples=3
    )
else:
    print("[ERROR] Model file not found")
```

```python
# Evaluate model on test set (uses loaded_model from validation cell)
test_image_dir = f"{project_location}data/coco128/images/test"
test_output_dir = os.path.join(volume_run_dir, "test_samples")

evaluate_model_on_split(
    model=loaded_model,
    image_dir=test_image_dir,
    split_name="test",
    output_dir=test_output_dir,
    run_id=run_id,
    registered_model_name=registered_model_name,
    organized_run_name=organized_run_name,
    num_samples=3
)
```

### Local serving test

Validate the registered model's serving format (base64 in → bbox out) before deployment.

```python
import base64
import matplotlib.pyplot as plt
import matplotlib.patches as patches
from PIL import Image
import io
import numpy as np

# Test registered model locally with base64 input (serving format)
print("=" * 60)
print("LOCAL MODEL TEST - BASE64 INPUT")
print("=" * 60)

client = MlflowClient()

# Ensure we have the registered model name (use widget parameter)
if 'registered_model_name' not in dir():
    registered_model_name = f"{catalog_name}.{schema_name}.{model_name}"

print(f"\nTesting model: {registered_model_name}\n")

try:
    # Get latest model version
    model_versions = client.search_model_versions(f"name='{registered_model_name}'")

    if model_versions:
        latest_version = model_versions[0].version
        print(f"[OK] Found model version: {latest_version}")
        print(f"   Status: {model_versions[0].status}")

        # Load model using pyfunc (this is what serving endpoint uses)
        model_uri = f"models:/{registered_model_name}/{latest_version}"
        serving_model = mlflow.pyfunc.load_model(model_uri)
        print(f"[OK] MLflow pyfunc model loaded successfully\n")

        # Get test images (skip first 3 used in test_samples evaluation)
        test_images = glob.glob(f"{project_location}data/coco128/images/test/*.jpg")
        if test_images:
            # Use images 10-12 (different from test_samples which uses 1-3)
            num_samples = min(3, len(test_images) - 3)
            sample_images = test_images[10:10+num_samples]  # Skip first 10 test images

            print(f"Testing with {num_samples} sample images (different from test_samples)\n")

            # Create color map for different classes
            colors = plt.cm.tab20(np.linspace(0, 1, 20))  # 20 distinct colors

            # Create visualization
            fig, axes = plt.subplots(1, num_samples, figsize=(15, 5))
            if num_samples == 1:
                axes = [axes]

            for i, test_image_path in enumerate(sample_images):
                print(f"Sample {i+1}/{num_samples}: {test_image_path.split('/')[-1]}")

                # Encode image as base64
                with open(test_image_path, 'rb') as f:
                    image_bytes = f.read()
                image_base64 = base64.b64encode(image_bytes).decode('utf-8')

                # Test pyfunc wrapper with base64 input
                input_df = pd.DataFrame({"image_base64": [image_base64]})
                predictions = serving_model.predict(input_df)

                # Load and display image
                image = Image.open(test_image_path)
                axes[i].imshow(image)
                axes[i].axis('off')

                # Draw bounding boxes from pyfunc predictions
                if len(predictions) > 0:
                    num_detections = len(predictions)

                    # Draw each bounding box with class-specific color
                    for idx, row in predictions.iterrows():
                        # Use xyxy coordinates
                        x1, y1, x2, y2 = row['bbox_x1'], row['bbox_y1'], row['bbox_x2'], row['bbox_y2']
                        width = x2 - x1
                        height = y2 - y1

                        # Get color based on class number
                        color = colors[int(row['class_num']) % len(colors)]

                        # Draw rectangle
                        rect = patches.Rectangle(
                            (x1, y1), width, height,
                            linewidth=2, edgecolor=color, facecolor='none'
                        )
                        axes[i].add_patch(rect)

                        # Add label with matching color
                        label = f"{row['class_name']} {row['confidence']:.2f}"
                        axes[i].text(
                            x1, y1 - 5, label,
                            color='white', fontsize=8,
                            bbox=dict(facecolor=color, alpha=0.8, pad=2)
                        )

                    axes[i].set_title(f"{test_image_path.split('/')[-1]}\n{num_detections} objects", fontsize=10)
                    print(f"   [OK] Detections: {num_detections} objects")

                    for idx, row in predictions.head(3).iterrows():
                        print(f"      - {row['class_name']}: {row['confidence']:.3f}")
                else:
                    axes[i].set_title(f"{test_image_path.split('/')[-1]}\nNo objects", fontsize=10)
                    print(f"   [OK] No objects detected")
                print()

            plt.tight_layout()
            plt.suptitle(f"Local Serving Test - MLflow PyFunc with Base64 (v{latest_version})", fontsize=14, y=1.02)
            plt.show()

        print("=" * 60)
        print("[OK] MODEL READY FOR DEPLOYMENT")
        print("=" * 60)
        print(f"\n[Test Summary]")
        print(f"   - Model: {registered_model_name} (v{latest_version})")
        print(f"   - Input format: Base64-encoded images ✓")
        print(f"   - MLflow pyfunc wrapper: ✓")
        print(f"   - Bounding boxes: ✓ (color-coded by class)")
        print(f"   - Test images: Different from test_samples evaluation")
        print(f"   - Status: Validated and ready")
        print(f"\n   Next: Deploy to serving endpoint")
    else:
        print(f"[ERROR] No versions found for: {registered_model_name}")
        print(f"\nPlease run training cell to register the model first.")
except Exception as e:
    print(f"[ERROR] {e}")
    import traceback
    traceback.print_exc()
```
