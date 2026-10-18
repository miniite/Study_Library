---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/model_update_triggers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when models are updated

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers)

<!-- explainer:start -->
> **From Microsoft Learn** - Trigger a Lakeflow Job when a Unity Catalog model is created, a model version is ready, or a model alias is set, without cron schedules or always-on clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Model update triggers are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Use model update triggers to automatically run a job when a model change occurs in [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>). This feature replaces the need for cron schedules or persistent clusters to track model updates.

Model update triggers are designed for two primary personas:

- **Data scientists** can trigger jobs when a new model version is ready or when an alias is set, on a single model or across multiple models at a time. For example, you can run validation, testing, or promotion jobs automatically whenever a model they own changes. See [Example: Validate models on new versions or aliases](#validate-models).
- **Administrators** can monitor all models across an entire metastore (or a schema). For example, admins can automatically audit every new model as they are created. See [Example: Audit models across a schema or metastore](#audit-many-models).

## Sections (read in order)

1. [How model update triggers work](<01_How_model_update_triggers_work.md>)
2. [Add a model update trigger](<02_Add_a_model_update_trigger.md>)
3. [Job parameters associated with model update triggers](<03_Job_parameters_associated_with_mod.md>)
4. [Configure a model update trigger with the Jobs API](<04_Configure_a_model_update_trigger_w.md>)
5. [Limitations](<05_Limitations.md>)
