---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/model_update_triggers/01_How_model_update_triggers_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when models are updated - How model update triggers work

[← overview](<_index.md>) · [Add a model update trigger →](<02_Add_a_model_update_trigger.md>) · section 1/5 of [Trigger jobs when models are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Trigger a Lakeflow Job when a Unity Catalog model is created, a model version is ready, or a model alias is set, without cron schedules or always-on clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A model update trigger monitors a scope in Unity Catalog for a model event and triggers a job run when a matching event occurs. When you configure a model update trigger, you choose a **scope** and a **condition**.

Available scopes include:

- **Model**: A single registered model.
- **Schema**: All models in a schema.
- **Metastore**: All models in the metastore. Only a metastore admin can configure a metastore-scoped trigger.

The condition determines when to trigger a run:

- **Model is created**: A new registered model is created in the scope.
- **Model version is ready**: A new model version becomes ready in the scope.
- **Model alias is set**: A specified alias is applied to a model version. You can specify up to 10 aliases per trigger, and the trigger responds when any of them are applied.

Model update triggers do not incur additional costs other than cloud provider costs.

### Batched updates

Model update triggers poll for new events approximately once per minute. The changes detected in each polling interval are batched and passed to the next job run as job parameters. See [Job parameters associated with model update triggers](#job-parameters).

A batch does not hold a fixed number of updates. Each run carries as many updates as fit within the 10,000-character limit for a job parameter value. The trigger adds updates to the batch one at a time and stops before the update that would exceed the limit, so the count depends on how long each serialized update is.

The parameter value is compact JSON: a bracketed list of objects separated by commas, where each object lists the model's full name, plus a version for **Model version is ready**, and both a version and an alias name for **Model alias is set**. These names consume the limit, so shorter model and alias names leave room for more updates in each run.

For example, one **Model alias is set** update for a model named `main.ml_models.fraud_detection` at version `123` with the alias `champion` serializes to 84 characters:

```json
{"full_name":"main.ml_models.fraud_detection","version":123,"alias_name":"champion"}
```

Every update after the first also costs one character for the comma that separates it from the previous update, and the enclosing brackets cost two. The number of updates that fit is therefore the largest count `n` for which `2 + 84n + (n - 1)` stays within 10,000, which is 117 updates for a total of 9,946 characters.

Repeating that calculation for each condition, using the same model name and, where the condition includes them, a three-digit version and the alias `champion`:

| Condition | Characters per update | Updates per run |
| --- | --- | --- |
| **Model is created** | 46 | 212 |
| **Model version is ready** | 60 | 163 |
| **Model alias is set** | 84 | 117 |

Longer names lower these numbers. With a 200-character model name, a run carries 46 updates for **Model is created**, 43 for **Model version is ready**, and 39 for **Model alias is set**. Replacing the short alias with a 50-character one lowers **Model alias is set** from 117 updates to 78.

When more updates are pending than fit in a single run, the trigger carries the remainder to later runs, one batch per polling interval. Brief bursts are expected and clear over the following minutes. If a scope produces updates faster than the trigger can process them for a sustained period, the trigger runs on every interval without catching up and eventually fails and stops. See [Sustained high event volume](#high-volume).

### Sustained high event volume

A model update trigger works best for scopes where updates arrive no faster, on average, than a single run can carry. See [Batched updates](#batched-updates).

To guard against an ever-growing backlog, a trigger that runs on every polling interval continuously for approximately one hour fails and stops. The failure is reported on the trigger. The trigger does not recover automatically, and no further runs start until you recover it manually.

To recover the trigger:

1. Reduce the rate of updates so that a single run can keep up. For example, narrow the trigger's scope or split the monitoring across multiple triggers as described in the recommendations below. If you skip this step, the trigger fails again after recovery.
2. Reset the trigger by pausing and unpausing it. Pausing clears the trigger's accumulated state so that it resumes from the current point. Use the **Schedules & Triggers** section of the **Job details** pane, or set `pause_status` to `PAUSED` and then to `UNPAUSED` with the Jobs API. See [Manage existing triggers](<../triggers.md#manage>).

The advanced options (**Minimum time between triggers** and **Wait after last change**) control how often runs are created, but they do not change how many updates a run processes. They do not prevent this failure when updates consistently arrive faster than a run can carry them.

To monitor a high-volume scope reliably:

- Narrow each trigger's scope. Use schema- or model-scoped triggers rather than a single metastore-scoped trigger, so that a burst in one area does not stop monitoring for the entire metastore.
- Split monitoring across multiple triggers and jobs so that each trigger watches a lower-volume scope.
- Keep the triggered job lightweight and use a For each task to process each update. See [Process model updates with a For each task](#process-model-updates-with-a-for-each-task).
- For sustained high volume across a broad scope, contact your Azure Databricks account team to discuss options.

## Requirements

The following are required to use model update triggers:

- The workspace must have [Unity Catalog enabled](<../../27_Unity_Catalog/enable_workspaces.md>).
- You must have `EXECUTE` privilege on the target model or schema you want the trigger to monitor. Without `EXECUTE`, reads and writes to those models might fail.
- To configure a metastore-scoped trigger, you must be a metastore admin. You must also grant yourself `EXECUTE` permission on every current and future catalog in the metastore so the job can access any model in Unity Catalog.
