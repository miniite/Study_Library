---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/recover_streaming/04_Recovery_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover a pipeline from streaming checkpoint failure - Recovery options

[← Example: Pipeline failure due to code change](<03_Example_Pipeline_failure_due_to_co.md>) · [overview ↑](<_index.md>) · section 4/4 of [Recover a pipeline from streaming checkpoint failure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Recover a pipeline from an invalid or corrupted streaming checkpoint using a full refresh, backup and backfill, or a selective checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming](https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table compares your options. **Rewind** reprocesses a *healthy* pipeline from an earlier point in time; the other three recover a pipeline that is blocked by an invalid or corrupted checkpoint. They differ in complexity, cost, and data-durability requirements:

| Methods | Complexity | Cost | Potential data loss | Potential data duplication | Requires initial snapshot | Full table reset |
| --- | --- | --- | --- | --- | --- | --- |
| **[Rewind](<../rewind/_index.md>)** | Low | Low (reprocesses only the affected window) | No | No | No | No |
| **[Full table refresh](<../updates/_index.md>)** | Low | Medium | Yes (If no initial snapshot is available or if raw files have been deleted at source.) | No (For apply changes target table.) | Yes | Yes |
| **[Full table refresh with backup and backfill](<../flows_backfill/_index.md>)** | Medium | High | No | No (For idempotent sinks. For example, auto CDC.) | No | No |
| **[Reset table checkpoint](<../updates/_index.md>)** | Medium-High (Medium for append-only sources that provide immutable offsets.) | Low | No (Requires careful consideration.) | No (For idempotent writers. For example, auto CDC to the target table only.) | No | No |

Medium-High complexity depends on the streaming source type and the complexity of the query.

Rewind requires a pipeline on the **Preview** channel with the `pipelines.rewind.betaEnabled` config flag set, and supported sources and sinks. It reprocesses a pipeline from an earlier point; it does not recover an invalid or corrupted checkpoint or a checkpoint-incompatible code change. For those, use one of the other three methods. See [Rewind and replay a pipeline](<../rewind/_index.md>).

### Recommendations

- Use **Rewind** when the pipeline is healthy but produced incorrect data from a known point in time, and you want to preserve operator state while reprocessing only the affected window. It is the simplest option when it applies, but it requires the Preview channel and supported sources and sinks, and it cannot recover a corrupted checkpoint or a checkpoint-incompatible change.
- Use a full table refresh if you do not want to deal with the complexity of a checkpoint reset, and you can recompute the whole table. A full refresh also gives you an option to make code changes.
- Use full table refresh with backup and backfill if you do not want to deal with the complexity of checkpoint reset, and you are okay with the additional cost of taking a backup and backfilling the historical data.
- Use the reset table checkpoint if you must preserve the existing data in the table and continue processing new data incrementally. However, this approach requires careful handling of the checkpoint reset to check that the existing data in the table is not lost and that the pipeline can continue processing new data.

### Reset checkpoint and continue incrementally

To reset the checkpoint and continue processing incrementally, follow these steps:

1. Stop the pipeline: Make sure the pipeline has no active updates running.
2. Determine the starting position for the new checkpoint: Identify the last successful offset or timestamp from which you want to continue processing. This is typically the latest offset successfully processed before the failure occurred.

   Because you are reading the JSON files using Auto Loader in the previous example, you can use the `modifiedAfter` option to set a timestamp for when Auto Loader starts processing new files.

   For Kafka sources, you can use the `startingOffsets` option to specify the offsets from which the streaming query should start processing new data.

   For Delta Lake sources, you can use the `startingVersion` option to specify the version from which the streaming query should start processing new data.
3. Make code changes: You can modify the streaming query to remove the `dropDuplicates()` API or make other changes. Also check that you have added the `modifiedAfter` option to the Auto Loader read path.

   ```python
   @dp.temporary_view(name="customers_incremental_view")
   def query():
       return (
       spark.readStream.format("cloudFiles")
           .option("cloudFiles.format", "json")
           .option("cloudFiles.inferColumnTypes", "true")
           .option("cloudFiles.includeExistingFiles", "true")
           .option("modifiedAfter", "2025-04-09T06:15:00")
           .load(customers_incremental_path)
           # .dropDuplicates(["customer_id"])
       )
   ```

   Note

   Providing an incorrect `modifiedAfter` timestamp can lead to data loss or duplication. Check that the timestamp is set correctly to avoid processing old data again or missing new data.

   If your query has a stream-stream join or stream-stream union, you must apply the above strategy for all participating streaming sources. For example:

   ```python
   cdc_1 = spark.readStream.format("cloudFiles")...
   cdc_2 = spark.readStream.format("cloudFiles")...
   cdc_source = cdc_1.union(cdc_2)
   ```
4. Identify the flow names associated with the streaming table for which you want to reset the checkpoint. You must pass each flow name in a fully qualified `catalog.schema.flow_name` format. In the example, the fully qualified flow name is `my_catalog.my_schema.customers_incremental_flow`. The flow uses an explicit `flow_name` parameter of `customers_incremental_flow`. If you do not set an explicit flow name, the default flow name is the fully qualified target table name in `catalog.schema.table` format (for example, `my_catalog.my_schema.customers`). You can find flow names in the pipeline code, the pipeline UI, or the pipeline event logs.
5. Reset the checkpoint: Create a Python notebook and attach it to a Azure Databricks cluster.

   You’ll need the following information to be able to reset the checkpoint:

   - Azure Databricks workspace URL
   - Pipeline ID
   - Flow name(s) for which you are resetting the checkpoint

   ```python
   import requests
   import json

   # Define your Databricks instance and pipeline ID
   databricks_instance = "<DATABRICKS_URL>"
   token = dbutils.notebook.entry_point.getDbutils().notebook().getContext().apiToken().get()
   pipeline_id = "<YOUR_PIPELINE_ID>"
   flows_to_reset = ["<YOUR_FLOW_NAME>"]
   # Set up the API endpoint
   endpoint = f"{databricks_instance}/api/2.0/pipelines/{pipeline_id}/updates"

   # Set up the request headers
   headers = {
       "Authorization": f"Bearer {token}",
       "Content-Type": "application/json"
   }

   # Define the payload
   payload = {
       "reset_checkpoint_selection": flows_to_reset
   }

   # Make the POST request
   response = requests.post(endpoint, headers=headers, data=json.dumps(payload))

   # Check the response
   if response.status_code == 200:
       print("Pipeline update started successfully.")
   else:
       print(f"Error: {response.status_code}, {response.text}")
   ```
6. Run the Pipeline: The pipeline starts processing new data from the specified starting position with a fresh checkpoint, preserving existing table data while continuing incremental processing.

## Best practices

- Avoid using private preview features in production.
- Test your changes before making changes in your production environment.
  - Create a test pipeline, ideally in a lower environment. If this is not possible, try to use a different catalog and schema for your test.
  - Reproduce the error.
  - Apply the changes.
  - Validate the results and make a decision on go/no-go.
  - Roll out the changes to your production pipelines.
