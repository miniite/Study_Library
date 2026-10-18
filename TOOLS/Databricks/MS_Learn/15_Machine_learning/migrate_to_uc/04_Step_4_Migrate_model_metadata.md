---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/migrate_to_uc/04_Step_4_Migrate_model_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workflows and models to Unity Catalog - Step 4. Migrate model metadata

[← Step 3. Copy model versions](<03_Step_3_Copy_model_versions.md>) · [Step 6. (Optional) Create a deployment job →](<05_Step_6_Optional_Create_a_deploymen.md>) · section 4/5 of [Migrate workflows and models to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Migrate models to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/manage-model-lifecycle/migrate-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to map workspace registry-level metadata to Unity Catalog model and model version metadata, such as stages, tags, and descriptions.

### Stages

The Workspace Model Registry used the concept of "stages", such as `Staging` and `Production`, to track the model lifecycle. You could search for or call models by stage. In Unity Catalog, stages have been replaced by [aliases](<../manage_model_lifecycle/_index.md>) for calling a model and by [tags](#tags) for labeling models.

For simple migration of Workspace Model Registry stages, you can directly use "Production" and "Staging" or any other alias names you prefer. In the Workspace Model Registry, multiple model versions could be in the same stage, and the latest version was called when you referenced a model version. In Unity Catalog, an alias is assigned to a unique model version.

For simple migration of stage labels, use tags to label model versions as "Production", "Staging", or "Archived". You can use any other label as well. For more info on tags, see [Tags](#tags).

In the Workspace Model Registry, the lifecycle of a model version was tracked by stage, and human approval was required for a transition request. In Unity Catalog, the lifecycle of a model version is managed by a [deployment job](<../deployment_job/_index.md>). Each task in the deployment job corresponds to a "stage". Deployment jobs allow you to customize the model lifecycle and accommodate more complicated workflows than the Workspace Model Registry. Deployment jobs still accommodate human approvals. For details, see [MLflow 3 deployment jobs](<../deployment_job/_index.md>).

### Tags

In Unity Catalog, you create [tags](https://learn.microsoft.com/en-us/admin/governed-tags/) on the model or model version.

![Add tags button in Unity Catalog model version UI.](<../../_media/uc_model_add_tags_9cd820_ae2ecd.png>)

To search for a model by tag in Catalog Explorer, type the key or value into the search box:

![Search for models by tag in the Unity Catalog model UI.](<../../_media/search_by_tag_f548b7_a81c84.png>)

In Catalog Explorer, you can use tags only to search for models, not model versions. The MLflow client does not support searching for models by Unity Catalog tags. Unity Catalog allows at most 50 tags per object.

### Description and comments

You can add descriptions to the model and model version. Unity Catalog also provides the option of an [AI-generated description for the model](<../../06_Data_guides/ai_comments.md>).

![Add model or model version description in Unity Catalog.](<../../_media/uc_model_add_description_b871a8_349909.png>)

Models in Unity Catalog don't have a corresponding location for the information shown in the **Activities** section on the model version page in the workspace model registry. If there is information in that section that you want to transfer with the model version, copy it into the **Description** section of the model version page in Unity Catalog.

## Step 5. Update all workloads and endpoints

After you migrate models and model versions to Unity Catalog, update all jobs, notebooks, and other workloads, including model serving endpoints, to use the versions in Unity Catalog.
