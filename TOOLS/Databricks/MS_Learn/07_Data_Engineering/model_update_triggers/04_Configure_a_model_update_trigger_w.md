---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/model_update_triggers/04_Configure_a_model_update_trigger_w"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when models are updated - Configure a model update trigger with the Jobs API

[← Job parameters associated with model update triggers](<03_Job_parameters_associated_with_mod.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Trigger jobs when models are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Trigger a Lakeflow Job when a Unity Catalog model is created, a model version is ready, or a model alias is set, without cron schedules or always-on clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure a model update trigger by adding a `trigger` object to a `jobs/create`, `jobs/update`, or `jobs/reset` operation. The following example uses `jobs/update`:

```json
{
  "job_id": 574587036927544,
  "new_settings": {
    "trigger": {
      "pause_status": "UNPAUSED",
      "model": {
        "securable_name": "main.default",
        "condition": "MODEL_ALIAS_SET",
        "aliases": ["alias1", "alias2"],
        "min_time_between_triggers_seconds": 3600,
        "wait_after_last_change_seconds": 120
      }
    },
    "parameters": [
      {
        "default": "{{job.trigger.model.updates}}",
        "name": "events"
      }
    ]
  }
}
```

For the `model` trigger object:

- `securable_name`: The schema or model to monitor. Leave empty or omit it to monitor the entire metastore.
- `condition`: One of `MODEL_CREATED`, `MODEL_VERSION_READY`, or `MODEL_ALIAS_SET`.
- `aliases`: The aliases to monitor. Applies only to the `MODEL_ALIAS_SET` condition.

## Receive notifications of failed model update triggers

To be notified if a model update trigger fails to evaluate, configure email or system destination notifications on job failure. See [Add notifications on a job](<../notifications.md>).
