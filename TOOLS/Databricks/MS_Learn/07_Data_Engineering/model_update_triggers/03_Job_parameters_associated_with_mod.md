---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/model_update_triggers/03_Job_parameters_associated_with_mod"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when models are updated - Job parameters associated with model update triggers

[← Add a model update trigger](<02_Add_a_model_update_trigger.md>) · [Configure a model update trigger with the Jobs API →](<04_Configure_a_model_update_trigger_w.md>) · section 3/5 of [Trigger jobs when models are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Trigger a Lakeflow Job when a Unity Catalog model is created, a model version is ready, or a model alias is set, without cron schedules or always-on clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/model-update-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a model update trigger fires, information about the changes that triggered the run is available to the job run through the `{{job.trigger.model.updates}}` dynamic value reference. The value is a JSON list of the model updates in the batch:

```json
[
  {
    "full_name": "model.full.name1",
    "version": 123,
    "alias_name": "prod"
  }
]
```

The fields are populated as follows:

- `full_name`: Always populated with the name of the model that was created or updated.
- `version`: Populated for **Model version is ready** events with the version that became ready, and for **Model alias is set** events with the version that had the alias set.
- `alias_name`: Populated only for **Model alias is set** events with the name of the alias that was set.

For example, the parameter value for each condition is as follows:

- **Model is created**:

  ```json
  [{ "full_name": "model.number.one" }, { "full_name": "model.number.two" }]
  ```
- **Model version is ready**:

  ```json
  [
    { "full_name": "model.number.one", "version": 7 },
    { "full_name": "model.number.two", "version": 3 }
  ]
  ```
- **Model alias is set**:

  ```json
  [
    { "full_name": "model.number.one", "version": 7, "alias_name": "prod" },
    { "full_name": "model.number.two", "version": 3, "alias_name": "staging" }
  ]
  ```

To make the updates available to a task, add a job parameter whose value is `{{job.trigger.model.updates}}`. To add a parameter, click **Edit parameters** in the job's side panel, then set the parameter value to `{{job.trigger.model.updates}}`. For more information on job parameters, see [Parameterize jobs](<../parameters_60d125.md>).

The following notebook reads a parameter named `events` and processes the model updates passed to the run:

```python
import json

json_list = dbutils.widgets.get("events")
data = json.loads(json_list)

for item in data:
    print(f"Full Name: {item['full_name']}, Version: {item.get('version')}, Alias Name: {item.get('alias_name')}")
```

### Process model updates with a For each task

A [For each task](<../for_each.md>) runs a nested task once per element in a list. For model update triggers, you can run one iteration per element in `{{job.trigger.model.updates}}`:

1. Configure the **For each** task to take `{{job.trigger.model.updates}}` as its input.
2. Configure the nested task to read the values for each input provided by the iteration.
3. Each update's values are available as widget parameters to the nested task.

The following notebook reads the per-iteration values in a nested task:

```python
full_name = dbutils.widgets.get("full_name")
version = dbutils.widgets.get("version")
alias_name = dbutils.widgets.get("alias_name")

print(f"Full Name: {full_name}, Version: {version}, Alias Name: {alias_name}")
```
