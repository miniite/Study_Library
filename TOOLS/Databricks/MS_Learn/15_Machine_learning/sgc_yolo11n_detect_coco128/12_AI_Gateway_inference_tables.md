---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/12_AI_Gateway_inference_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - AI Gateway inference tables

[← Model deployment](<11_Model_deployment.md>) · [Next steps →](<13_Next_steps.md>) · section 12/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**AI Gateway is configured automatically** when creating new endpoints. For existing endpoints being updated, AI Gateway is enabled separately after the model update.

**Key behaviors:**

- **Table Creation**: AI Gateway creates the inference table automatically AFTER the first request is made to the endpoint, not when AI Gateway is configured. The table structure is created immediately, but remains empty until requests are logged.
- **Logging Delay**: There is typically a delay (usually 2-5 minutes) between when an inference request is made and when the request/response data appears in the payload table. This is normal behavior; the data is being processed and written asynchronously.
- **Verification**: After running the test endpoint cell below, wait a few minutes then query the table to see logged requests:

  ```sql
  SELECT * FROM `main`.`default`.`yolo11n_coco128_sgc_endpoint_payload`
  ORDER BY timestamp_ms DESC LIMIT 10
  ```

```python
# Check deployment approval
if 'PROCEED_WITH_DEPLOYMENT' not in dir() or not PROCEED_WITH_DEPLOYMENT:
    print("\n" + "="*60)
    print("⚠️  DEPLOYMENT SKIPPED - NOT APPROVED")
    print("="*60)
    print("\n[Reason]")
    print("   PROCEED_WITH_DEPLOYMENT flag is not set to True")
    print("\n[To Enable Deployment]")
    print("   1. Go to cell 35")
    print("   2. Set PROCEED_WITH_DEPLOYMENT = True")
    print("   3. Re-run cell 34 and deployment cells")
    print("\n" + "="*60)
else:
    # Deployment approved - proceed with endpoint testing
    import json
    import base64
    import glob
    import random

    print("=" * 60)
    print("TESTING DEPLOYED ENDPOINT")
    print("=" * 60)

    print(f"\nEndpoint: {endpoint_name}\n")

    try:
        test_images = glob.glob(f"{project_location}data/coco128/images/test/*.jpg")

        if test_images:
            test_image_path = random.choice(test_images)
            print(f"Test image: {os.path.basename(test_image_path)} (randomly selected from {len(test_images)} test images)")

            # Encode image as base64
            print(f"[INFO] Encoding image as base64...")
            with open(test_image_path, 'rb') as f:
                image_bytes = f.read()
            image_base64 = base64.b64encode(image_bytes).decode('utf-8')

            # Test endpoint with base64 input
            print(f"[INFO] Testing endpoint with base64 input...\n")
            input_data = {"dataframe_records": [{"image_base64": image_base64}]}

            response = w.serving_endpoints.query(
                name=endpoint_name,
                dataframe_records=input_data["dataframe_records"]
            )

            print(f"[OK] Endpoint test successful!\n")
            print(f"Response preview:")
            response_dict = response.as_dict()
            print(json.dumps(response_dict, indent=2)[:500])

            print("\n" + "=" * 60)
            print("[OK] DEPLOYMENT COMPLETE")
            print("=" * 60)

            print(f"\n[Deployment Summary]")
            print(f"   - Endpoint: {endpoint_name}")
            print(f"   - Model: {registered_model_name} (v{model_version})")
            print(f"   - Status: Ready and tested")
            print(f"   - AI Gateway: Enabled")
            print(f"   - Input format: Base64-encoded images")
            print(f"   - Inference table: {catalog_name}.{schema_name}.{endpoint_name}_payload")

            # Get workspace URL for links
            workspace_url = spark.conf.get("spark.databricks.workspaceUrl")
            endpoint_url = f"https://{workspace_url}/ml/endpoints/{endpoint_name}"
            table_url = f"https://{workspace_url}/explore/data/{catalog_name}/{schema_name}/{endpoint_name}_payload"

            print(f"\n[Links]")
            print(f"   - Endpoint: {endpoint_url}")
            print(f"   - Inference table: {table_url}")

            print(f"\n[Usage Example]")
            print(f"   import base64")
            print(f"   with open('image.jpg', 'rb') as f:")
            print(f"       img_b64 = base64.b64encode(f.read()).decode('utf-8')")
            print(f"   ")
            print(f"   w.serving_endpoints.query(")
            print(f"       name='{endpoint_name}',")
            print(f"       dataframe_records=[{{'image_base64': img_b64}}]")
            print(f"   )")

            print(f"\n[Monitor Inference]")
            print(f"   SELECT * FROM {catalog_name}.{schema_name}.{endpoint_name}_payload")
            print(f"   ORDER BY timestamp_ms DESC LIMIT 10")

        else:
            print("[WARNING] No test images found")

    except Exception as e:
        print(f"[ERROR] Endpoint test failed: {e}")
        import traceback
        traceback.print_exc()
        print(f"\n[INFO] Verify endpoint is ready and AI Gateway is configured")
```

```python
# ============================================================
# VISUALIZE ENDPOINT PREDICTIONS
# ============================================================
# Draws bounding boxes returned by the serving endpoint onto
# the test image used in the previous cell.

import matplotlib.pyplot as plt
import matplotlib.patches as patches
from PIL import Image
import numpy as np

if 'response_dict' not in dir() or 'test_image_path' not in dir():
    print("[SKIP] Run the 'Test Deployed Endpoint' cell first.")
else:
    img = Image.open(test_image_path)
    fig, (ax_orig, ax) = plt.subplots(1, 2, figsize=(20, 9))

    # Left panel: original image
    ax_orig.imshow(img)
    ax_orig.set_title("Original", fontsize=13)
    ax_orig.axis("off")

    # Right panel: image with endpoint detections drawn
    ax.imshow(img)

    # Parse predictions from the endpoint response
    predictions = response_dict.get("predictions", [])
    if isinstance(predictions, list) and len(predictions) > 0:
        # predictions is a list of dicts (one per detection)
        # or a list with one element that is a list of dicts
        if isinstance(predictions[0], dict) and "class_name" in predictions[0]:
            detections = predictions
        elif isinstance(predictions[0], list):
            detections = predictions[0]
        else:
            detections = predictions
    else:
        detections = []

    # Color map for distinct classes
    unique_classes = list({d.get("class_name", "?") for d in detections})
    cmap = plt.get_cmap("tab10", max(len(unique_classes), 1))
    class_colors = {cls: cmap(i) for i, cls in enumerate(unique_classes)}

    for det in detections:
        x1 = det.get("bbox_x1", 0)
        y1 = det.get("bbox_y1", 0)
        x2 = det.get("bbox_x2", 0)
        y2 = det.get("bbox_y2", 0)
        cls_name = det.get("class_name", "?")
        conf = det.get("confidence", 0)
        color = class_colors.get(cls_name, "lime")

        rect = patches.Rectangle(
            (x1, y1), x2 - x1, y2 - y1,
            linewidth=2, edgecolor=color, facecolor="none"
        )
        ax.add_patch(rect)
        ax.text(
            x1, y1 - 4,
            f"{cls_name} {conf:.2f}",
            fontsize=9, color="white",
            bbox=dict(facecolor=color, alpha=0.7, pad=1, edgecolor="none")
        )

    ax.set_title(f"Endpoint Detections — {len(detections)} objects", fontsize=13)
    ax.axis("off")
    plt.tight_layout()
    plt.show()

    print(f"\n[INFO] {len(detections)} detections drawn from endpoint response")
    print(f"   Classes: {', '.join(sorted(unique_classes))}")
```

```python
# ============================================================
# DETECTION SUMMARY TABLE
# ============================================================
# Tabular summary of the endpoint detections drawn in the cell above.

import pandas as pd

if 'detections' not in dir():
    print("[SKIP] Run the 'Visualize Endpoint Predictions' cell first.")
elif len(detections) == 0:
    print("[INFO] No detections returned by the endpoint for this image.")
else:
    det_df = pd.DataFrame(detections)

    # Per-class summary: count + confidence stats
    summary_df = (
        det_df.groupby("class_name")
        .agg(
            count=("confidence", "size"),
            avg_confidence=("confidence", "mean"),
            min_confidence=("confidence", "min"),
            max_confidence=("confidence", "max"),
        )
        .round(3)
        .reset_index()
        .sort_values("count", ascending=False)
        .reset_index(drop=True)
    )

    # Per-detection detail, sorted by confidence
    detail_cols = [c for c in ["class_name", "confidence", "bbox_x1", "bbox_y1", "bbox_x2", "bbox_y2"] if c in det_df.columns]
    detail_df = det_df[detail_cols].copy()
    for c in detail_df.columns:
        if c != "class_name":
            detail_df[c] = detail_df[c].round(2)
    detail_df = detail_df.sort_values("confidence", ascending=False).reset_index(drop=True)

    print(f"[Per-class summary] {len(detections)} detections across {summary_df.shape[0]} class(es)")
    print(summary_df.to_string(index=False))

    print("\n[Per-detection detail]")
    print(detail_df.to_string(index=False))
```
