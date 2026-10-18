---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/workspace_model_registry/05_Transition_a_model_stage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model lifecycle using the Workspace Model Registry (legacy) - Transition a model stage

[← Control access to models](<04_Control_access_to_models.md>) · [Use model for inference →](<06_Use_model_for_inference.md>) · section 5/10 of [Manage model lifecycle using the Workspace Model Registry (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how to manage the lifecycle of MLflow Models in the Workspace Model Registry (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/workspace-model-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A model version has one of the following stages: **None**, **Staging**, **Production**, or **Archived**. The **Staging** stage is meant for model testing and validating, while the **Production** stage is for model versions that have completed the testing or review processes and have been deployed to applications for live scoring. An Archived model version is assumed to be inactive, at which point you can consider [deleting it](#delete-a-model-or-model-version). Different versions of a model can be in different stages.

A user with appropriate [permission](#permissions) can transition a model version between stages. If you have permission to transition a model version to a particular stage, you can make the transition directly. If you do not have permission, you can request a stage transition and a user that has permission to transition model versions can [approve, reject, or cancel the request](#str).

You can transition a model stage using the UI or [using the API](#transition-stage-api).

### Transition a model stage using the UI

Follow these instructions to transition a model's stage.

1. To display the list of available model stages and your available options, in a model version page, click the drop down next to **Stage:** and request or select a transition to another stage.

   ![Stage transition options](<../../_media/stage_options_e79b22_8912b1.png>)
2. Enter an optional comment and click **OK**.

#### Transition a model version to the Production stage

After testing and validation, you can transition or request a transition to the Production stage.

Workspace Model Registry allows more than one version of the registered model in each stage. If you want to have only one version in Production, you can transition all versions of the model currently in Production to Archived by checking **Transition existing Production model versions to Archived**.

#### Approve, reject, or cancel a model version stage transition request

A user without stage transition permission can request a stage transition. The request appears in the **Pending Requests** section in the model version page:

![Transition to production](<../../_media/handle_transition_request_b468e5_41a05a.png>)

To approve, reject, or cancel a stage transition request, click the **Approve**, **Reject**, or **Cancel** link.

The creator of a transition request can also cancel the request.

#### View model version activities

To view all the transitions requested, approved, pending, and applied to a model version, go to the Activities section. This record of activities provides a lineage of the model's lifecycle for auditing or inspection.

### Transition a model stage using the API

Users with appropriate [permissions](#permissions) can transition a model version to a new stage.

To update a model version stage to a new stage, use the MLflow Client API `transition_model_version_stage()` method:

```python
  client = MlflowClient()
  client.transition_model_version_stage(
    name="<model-name>",
    version=<model-version>,
    stage="<stage>",
    description="<description>"
  )
```

The accepted values for `<stage>` are: `"Staging"|"staging"`, `"Archived"|"archived"`, `"Production"|"production"`, `"None"|"none"`.
