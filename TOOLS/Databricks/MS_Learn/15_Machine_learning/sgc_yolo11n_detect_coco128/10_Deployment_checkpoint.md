---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/10_Deployment_checkpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - Deployment checkpoint

[← Model evaluations](<09_Model_evaluations.md>) · [Model deployment →](<11_Model_deployment.md>) · section 10/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Manual gate before creating/updating the serving endpoint. Set the `Proceed with Deployment` widget to `true` to continue.

```python
# ============================================================
# DEPLOYMENT CHECKPOINT
# ============================================================
# This cell acts as a safety gate before deployment cells.
# Set the 'Proceed with Deployment' widget to 'true' to continue.
# ============================================================

# Get deployment approval from widget (set in cell 11)
PROCEED_WITH_DEPLOYMENT = dbutils.widgets.get("proceed_with_deployment") == "true"

if not PROCEED_WITH_DEPLOYMENT:
    message = """
============================================================
⚠️  DEPLOYMENT PAUSED - MANUAL CONFIRMATION REQUIRED
============================================================

This checkpoint prevents accidental execution of deployment cells.

[To Proceed]
   1. Review the model validation results above
   2. Verify the model is ready for deployment
   3. Set 'Proceed with Deployment' widget to 'true' (top of notebook)
   4. Re-run this cell

[What Happens Next]
   - Cell 37: Create/update serving endpoint (AI Gateway enabled automatically)
   - Cell 39: Test deployed endpoint

[Safety Note]
   This checkpoint ensures you don't accidentally deploy
   an unvalidated model or overwrite a production endpoint.

[For 'Run All']
   Deployment cells will skip execution if not approved.
   No errors will be raised.

============================================================
⏸️  DEPLOYMENT PAUSED - AWAITING APPROVAL
============================================================
"""
    dbutils.notebook.exit(message)
else:
    message = """
============================================================
✓ DEPLOYMENT CHECKPOINT PASSED
============================================================

[Confirmation]
   User has manually approved deployment
   Execution will stop here for manual control

[Next Steps - Run Manually]
   1. Run cell 37: Create/update serving endpoint (AI Gateway enabled automatically)
   2. Wait for endpoint to be ready (10-20 minutes)
   3. Run cell 39: Test deployed endpoint

[Why Manual Execution?]
   - Endpoint provisioning takes 10-20 minutes
   - You can monitor progress in the UI
   - Each step requires verification before proceeding
   - Prevents accidental 'Run All' through deployment

============================================================
⏸️  STOPPING HERE - RUN DEPLOYMENT CELLS MANUALLY
============================================================
"""
    dbutils.notebook.exit(message)
```
