---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/migrate_to_uc/05_Step_6_Optional_Create_a_deploymen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workflows and models to Unity Catalog - Step 6. (Optional) Create a deployment job

[← Step 4. Migrate model metadata](<04_Step_4_Migrate_model_metadata.md>) · [overview ↑](<_index.md>) · section 5/5 of [Migrate workflows and models to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Migrate models to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A deployment job automatically triggers whenever a new model version is created and automates the evaluation, approval, and deployment workflow. For details, see [MLflow 3 deployment jobs](<../deployment_job/_index.md>).

You can set notifications to trigger on events such as the creation or approval of a model version. See [Add notifications on a job](<../../07_Data_Engineering/notifications.md>).

If you had email notifications set up for events in the Workspace Model Registry, migrate them as follows:

- New model version was created: Set up a deployment job that is triggered when a new model version is created, and an email notification when the job is triggered.
- Stage transition request: Stage transition requests correspond to approval tasks. Set an email notification for the approval task's success or failure.
- Stage transitions: Stage transitions correspond to job tasks. Set an email notification for the task's success or failure.
- New comments: Comments are not supported in Unity Catalog.

If you had webhooks set up for events, you can implement them in Unity Catalog as model event job triggers. Model triggers allow you to [automate Lakeflow Jobs](<../../07_Data_Engineering/triggers.md>) based on the creation of new models, model versions, or model aliases in Unity Catalog. Model triggers are in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Contact your Databricks representative for more information.

## Additional resources

The pages linked below describe how to migrate workflows (model training and batch inference jobs) from the Workspace Model Registry to Unity Catalog.

- [Upgrade ML workflows to target models in Unity Catalog](<../upgrade_workflows.md>)
- [Migrate model versions from Workspace Model Registry to Unity Catalog](<../migrate_models.md>)
