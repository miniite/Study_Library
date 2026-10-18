---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/recover_streaming/03_Example_Pipeline_failure_due_to_co"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover a pipeline from streaming checkpoint failure - Example: Pipeline failure due to code change

[← Pipeline checkpoints](<02_Pipeline_checkpoints.md>) · [Recovery options →](<04_Recovery_options.md>) · section 3/4 of [Recover a pipeline from streaming checkpoint failure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Recover a pipeline from an invalid or corrupted streaming checkpoint using a full refresh, backup and backfill, or a selective checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming](https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider a scenario where you have a pipeline that processes a change data feed along with the initial table snapshot from a cloud storage system, such as Amazon S3, and writes to an SCD-1 streaming table.

The pipeline has two streaming flows:

- `customers_incremental_flow`: Incrementally reads the `customer` source table CDC feed, filters out duplicate records, and upserts them into the target table.
- `customers_snapshot_flow`: One-time read the initial snapshot of the `customers` source table and upserts the records into the target table.

![Pipelines CDC example for recovering from checkpoint failure](<../../_media/dlt_recover_streaming_flow_9dac43_262b9c.png>)

```python
@dp.temporary_view(name="customers_incremental_view")
def query():
    return (
    spark.readStream.format("cloudFiles")
        .option("cloudFiles.format", "json")
        .option("cloudFiles.inferColumnTypes", "true")
        .option("cloudFiles.includeExistingFiles", "true")
        .load(customers_incremental_path)
        .dropDuplicates(["customer_id"])
    )

@dp.temporary_view(name="customers_snapshot_view")
def full_orders_snapshot():
    return (
        spark.readStream
        .format("cloudFiles")
        .option("cloudFiles.format", "json")
        .option("cloudFiles.includeExistingFiles", "true")
        .option("cloudFiles.inferColumnTypes", "true")
        .load(customers_snapshot_path)
        .select("*")
    )

dp.create_streaming_table("customers")

dp.create_auto_cdc_flow(
    flow_name = "customers_incremental_flow",
    target = "customers",
    source = "customers_incremental_view",
    keys = ["customer_id"],
    sequence_by = col("sequenceNum"),
    apply_as_deletes = expr("operation = 'DELETE'"),
    apply_as_truncates = expr("operation = 'TRUNCATE'"),
    except_column_list = ["operation", "sequenceNum"],
    stored_as_scd_type = 1
)
dp.create_auto_cdc_flow(
    flow_name = "customers_snapshot_flow",
    target = "customers",
    source = "customers_snapshot_view",
    keys = ["customer_id"],
    sequence_by = lit(0),
    stored_as_scd_type = 1,
    once = True
)
```

After deploying this pipeline, it runs successfully and starts processing the change data feed and initial snapshot.

Later, you realize that the deduplication logic in the `customers_incremental_view` query is redundant and causing a performance bottleneck. You remove the `dropDuplicates()` to improve performance:

```python
@dp.temporary_view(name="customers_raw_view")
def query():
    return (
    spark.readStream.format("cloudFiles")
        .option("cloudFiles.format", "json")
        .option("cloudFiles.inferColumnTypes", "true")
        .option("cloudFiles.includeExistingFiles", "true")
        .load()
        # .dropDuplicates()
    )
```

After removing the `dropDuplicates()` API and redeploying the pipeline, the update fails with the following error:

```
Streaming stateful operator name does not match with the operator in state metadata.
This is likely to happen when a user adds/removes/changes stateful operators of existing streaming query.
Stateful operators in the metadata: [(OperatorId: 0 -> OperatorName: dedupe)];
Stateful operators in current batch: []. SQLSTATE: 42K03 SQLSTATE: XXKST
```

This error indicates that the change is not allowed due to a mismatch between the checkpoint state and the current query definition, preventing the pipeline from progressing further.

Checkpoint-related failures can occur for various reasons beyond just removing the `dropDuplicates` API. Common scenarios include:

- Adding or removing stateful operators (for example, introducing or dropping `dropDuplicates()` or aggregations) in an existing streaming query.
- Adding, removing, or combining streaming sources in a previously checkpointed query (for example, unioning an existing streaming query with a new one, or adding/removing sources from an existing union operation).
- Modifying the state schema of stateful streaming operations (such as changing the columns used for deduplication or aggregation).

For a comprehensive list of supported and unsupported changes, refer to the [Spark Structured Streaming Guide](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html#recovery-semantics-after-changes-in-a-streaming-query) and [Types of changes in Structured Streaming queries](<../../22_Apache_Spark/checkpoints/01_Enable_checkpointing_for_Structure.md#types-of-changes-in-structured-streaming-queries>).
