---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/model_update_triggers/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when models are updated - Limitations

[← Configure a model update trigger with the Jobs API](<04_Configure_a_model_update_trigger_w.md>) · [overview ↑](<_index.md>) · section 5/5 of [Trigger jobs when models are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Trigger a Lakeflow Job when a Unity Catalog model is created, a model version is ready, or a model alias is set, without cron schedules or always-on clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model update triggers have the following limitations:

- A maximum of 100 model update triggers can be configured per workspace. This limit can be raised on a case-by-case basis.
- A single job run carries as many model updates as fit within the 10,000-character limit for a job parameter value, which is typically more than 100. Additional pending updates are processed in later runs, one batch per minute. See [Batched updates](#batched-updates).
- Each model update trigger can monitor up to 10 aliases.
- If a trigger runs on every polling interval continuously for approximately one hour, it fails with an error and stops triggering runs. It does not recover automatically: you must reduce the rate of updates and then reset the trigger by pausing and unpausing it. This happens when a scope produces updates faster than the trigger can process them for a sustained period. See [Sustained high event volume](#high-volume).
- To configure a metastore-scoped trigger, you must be a metastore admin and must grant yourself the `EXECUTE` privilege on every current and future catalog in Unity Catalog for the job to access any model.

## FAQ

### When should I use deployment jobs versus model update triggers?

Use model update triggers when you need to:

- Monitor model creation events or alias changes.
- Monitor events at a scope broader than a single model, such as a schema or metastore.
- Monitor many models with a single trigger, instead of configuring a separate job for each model.

Use [deployment jobs](<../../15_Machine_learning/deployment_job/_index.md>) when you need tight UI coupling and activity logs about the relationship between model version creation and job runs.
