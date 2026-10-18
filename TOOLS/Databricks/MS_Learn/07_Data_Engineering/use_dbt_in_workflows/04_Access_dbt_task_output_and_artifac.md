---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_dbt_in_workflows/04_Access_dbt_task_output_and_artifac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dbt transformations in Lakeflow Jobs - Access dbt task output and artifacts

[← API example](<03_API_example.md>) · [(Advanced) Run dbt with a custom profile →](<05_Advanced_Run_dbt_with_a_custom_pro.md>) · section 4/6 of [Use dbt transformations in Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Run dbt Core transformations as a task in a Lakeflow Job to automate, schedule, monitor, and archive your dbt project alongside other workflow tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-dbt-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After a dbt task runs, you can retrieve the task output programmatically using the Databricks CLI or Jobs API. The response includes inline logs and a download link for the archived artifacts.

Important

For multi-task jobs, use the individual dbt task run ID, not the parent job run ID. Using the parent run ID returns the following error:

```
Retrieving the output of runs with multiple tasks is not supported. Please retrieve the output of each individual task run instead.
```

The response includes the following fields for dbt tasks:

| Field | Description |
| --- | --- |
| `dbt_output.artifacts_link` | Download URL for the packaged dbt output artifacts, such as `dbt-output.tar.gz`. |
| `logs` | Inline dbt logs from the task run. |
| `logs_truncated` | Whether the returned `logs` value was truncated due to response size limits. If `true`, logs are still returned as a prefix of the full output. |
| `metadata` | Task run metadata including state, timing, IDs, and task configuration. |

### Databricks CLI

Use the `databricks jobs get-run-output` command to retrieve task output. Replace `<task_run_id>` with your dbt task's run ID.

```bash
databricks jobs get-run-output <task_run_id> --output JSON
```

### Jobs API

Send a `GET` request to the `runs/get-output` endpoint. Replace `<task_run_id>` with your dbt task's run ID.

```
GET /api/2.0/jobs/runs/get-output?run_id=<task_run_id>
```
