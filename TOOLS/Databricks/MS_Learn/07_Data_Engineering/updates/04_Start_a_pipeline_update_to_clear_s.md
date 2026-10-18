---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/updates/04_Start_a_pipeline_update_to_clear_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/updates"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a pipeline update - Start a pipeline update to clear selective streaming flows' checkpoints

[← Start a pipeline update for failed tables](<03_Start_a_pipeline_update_for_failed.md>) · [Check a pipeline for errors without waiting for tables to update →](<05_Check_a_pipeline_for_errors_withou.md>) · section 4/7 of [Run a pipeline update](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - A Lakeflow pipeline update starts compute, validates source code, and refreshes tables. Trigger updates manually, on a schedule, or programmatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/updates](https://learn.microsoft.com/en-us/azure/databricks/ldp/updates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can optionally reprocess data for selected streaming flows in your pipeline without clearing any already ingested data.

Note

Flows that are not selected are run using a REFRESH update. You can also specify `full_refresh_selection` or `refresh_selection` to selectively refresh other tables.

To start an update to refresh the selected streaming checkpoints, use the [updates](https://docs.databricks.com/api/workspace/pipelines/startupdate) request in the Lakeflow pipelines REST API.

The `reset_checkpoint_selection` parameter accepts a list of flow names. You must pass each flow name in a fully qualified `catalog.schema.flow_name` format. Using only the simple name (for example, `my_flow` instead of `my_catalog.my_schema.my_flow`) causes the pipeline update to fail with an `IllegalArgumentException`.

- If you defined a flow with an explicit name (for example, using the `flow_name` parameter in `create_auto_cdc_flow`), the fully qualified flow name is `<catalog>.<schema>.<flow_name>`.
- If you did not set an explicit flow name, the default flow name is the fully qualified target table name, in `catalog.schema.table` format.

You can find flow names in the pipeline UI or in the pipeline event logs.

The following example uses the `curl` command to call the `updates` request to start a pipeline update:

```bash
curl -X POST \
-H "Authorization: Bearer <your-token>" \
-H "Content-Type: application/json" \
-d '{
"reset_checkpoint_selection": ["my_catalog.my_schema.my_streaming_table"]
}' \
https://<your-databricks-instance>/api/2.0/pipelines/<your-pipeline-id>/updates
```

The following example resets the checkpoint for a flow defined with a custom name:

```bash
curl -X POST \
-H "Authorization: Bearer <your-token>" \
-H "Content-Type: application/json" \
-d '{
"reset_checkpoint_selection": ["my_catalog.my_schema.my_custom_flow_name"]
}' \
https://<your-databricks-instance>/api/2.0/pipelines/<your-pipeline-id>/updates
```
