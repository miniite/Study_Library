---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/04_Control_access_to_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - Control access to models

[← View models in the UI](<03_View_models_in_the_UI.md>) · [Transition a model stage →](<05_Transition_a_model_stage.md>) · section 4/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must have at least CAN MANAGE permission to configure permissions on a model. For information on model permission levels, see [MLflow model ACLs](<../../26_Security_compliance/access_control/_index.md>). A model version inherits permissions from its parent model. You cannot set permissions for model versions.

1. In the sidebar, click ![Models Icon](<../../_media/models_icon_ca4fa3_69c19f.png>) **Models**.
2. Select a model name.
3. Click **Permissions**. The Permission Settings dialog opens

   ![Model permissions button](<../../_media/model_permission_f94f7e_eb5bba.png>)
4. In the dialog, select the **Select User, Group or Service Principal…** drop-down and select a user, group, or service principal.

   ![Change MLflow model permissions](<../../_media/select_permission_077e19_aeb48e.png>)
5. Select a permission from the permission drop-down.
6. Click **Add** and click **Save**.

Workspace admins and users with CAN MANAGE permission at the registry-wide level can set permission levels on all models in the workspace by clicking **Permissions** on the Models page.
