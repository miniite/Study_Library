---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/create_fine_tune_run"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a training run using the Foundation Model Fine-tuning API (EoL)

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains how to use the Foundation Model Fine-tuning (now part of Databricks Model Training) API to create, configure, and manage training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/foundation-model-training/create-fine-tune-run); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Foundation Model Fine-tuning has reached end of life (EoL) and is no longer supported. The `databricks_genai` package and the Foundation Model Fine-tuning UI are no longer available.

For training and fine-tuning foundation models, Databricks recommends [AI Runtime](<../ai_runtime.md>), which provides a serverless, GPU-backed environment.

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) in the following regions: `centralus`, `eastus`, `eastus2`, `northcentralus`, and `westus`.

This article describes how to create and configure a training run using the Foundation Model Fine-tuning (now part of Databricks Model Training) API, and describes all of the parameters used in the API call. You can also create a run using the UI. For instructions, see [Create a training run using the Foundation Model Fine-tuning UI (EoL)](<../ui_247efd.md>).

## Sections (read in order)

1. [Requirements + Create a training run](<01_Requirements_Create_a_training_run.md>)
2. [Configure a training run](<02_Configure_a_training_run.md>)
