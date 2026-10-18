---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/03_View_models_in_the_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - View models in the UI

[← Quota limits](<02_Quota_limits.md>) · [Control access to models →](<04_Control_access_to_models.md>) · section 3/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Registered models page

The registered models page displays when you click ![Models Icon](<../../_media/models_icon_ca4fa3_69c19f.png>) **Models** in the sidebar. This page shows all of the models in the registry.

You can [create a new model](#create-a-new-registered-model-and-assign-a-logged-model-to-it) from this page.

Also from this page, workspace administrators can [set permissions for all models in the Workspace Model Registry](#permissions).

![Registered models](<../../_media/registered_models_a60a78_32d545.png>)

### Registered model page

To display the registered model page for a model, click a model name in the registered models page. The registered model page shows information about the selected model and a table with information about each version of the model. From this page, you can also:

- Set up [Model Serving](<../model_serving/_index.md>).
- [Automatically generate a notebook to use the model for inference](#use-model-for-inference).
- [Configure email notifications](#email-notification).
- [Compare model versions](#compare-model-versions).
- [Set permissions for the model](#permissions).
- [Delete a model](#delete-a-model-or-model-version).

![Registered model](<../../_media/registered_model_0e5202_e0d5a3.png>)

### Model version page

To view the model version page, do one of the following:

- Click a version name in the **Latest Version** column on the registered models page.
- Click a version name in the **Version** column in the registered model page.

This page displays information about a specific version of a registered model and also provides a link to the source run (the version of the notebook that was run to create the model). From this page, you can also:

- [Automatically generate a notebook to use the model for inference](#use-model-for-inference).
- [Delete a model](#delete-a-model-or-model-version).

![Model version](<../../_media/model_version_282b80_d67a3b.png>)
