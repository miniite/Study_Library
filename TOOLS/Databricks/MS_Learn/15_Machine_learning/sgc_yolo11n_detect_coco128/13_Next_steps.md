---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_yolo11n_detect_coco128/13_Next_steps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# YOLO11n object detection on Databricks AI Runtime - Next steps

[← AI Gateway inference tables](<12_AI_Gateway_inference_tables.md>) · [overview ↑](<_index.md>) · section 13/13 of [YOLO11n object detection on Databricks AI Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/13)** - Train a YOLO11n object detection model on the COCO128 dataset using Ultralytics on serverless GPU with MLflow tracking and Model Serving deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-yolo11n-detect-coco128); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Learn more about [Databricks AI Runtime](<../ai_runtime.md>) and the [AI Runtime environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five-gpu).
- Explore [Model Serving](<../model_serving/_index.md>) to deploy and manage your model endpoint.
- Scale this workflow to a larger dataset (1K+ images) by updating the data paths. See [NuInsSeg](https://github.com/databricks-industry-solutions/cv-playground/tree/main/projects/NuInsSeg) for a real-world example.

## Example notebook

#### YOLO11n object detection on Databricks AI Runtime

[Get notebook](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-yolo11n-detect-coco128.html)
