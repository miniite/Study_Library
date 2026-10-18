---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_depends_on/02_Order_foreachBatch_flows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Order pipeline flow execution with depends_on - Order foreachBatch flows

[← When to use flow ordering + Order flows with depends\_on](<01_When_to_use_flow_ordering_Order_fl.md>) · [Requirements and behavior →](<03_Requirements_and_behavior.md>) · section 2/3 of [Order pipeline flow execution with depends_on](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use depends\_on to order flows in Lakeflow pipelines, so a flow starts only after other flows finish, such as draining a backfill before a live stream starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `depends_on` on the append flow that targets a `foreachBatch` sink, not on the `@dp.foreach_batch_sink` decorator. A `foreachBatch` flow cannot be a one-time (`once`) flow. For sink behavior and retry considerations, see [Use ForEachBatch to write to arbitrary data sinks in pipelines](<../for_each_batch/_index.md>).

### Sequence foreachBatch flows in a triggered pipeline

In a triggered pipeline, a `foreachBatch` flow can be both a predecessor and a successor. The following example backfills a streaming table, exports its rows through a `foreachBatch` sink, and then processes the same rows through a second `foreachBatch` sink.

Both sink flows read `ordered_events`. The `depends_on="export_events"` dependency sequences the audit flow after the export flow, even though the audit flow does not read the export table. Replace `<catalog>` and `<schema>` with the catalog and schema for your source and destination tables.

```python
import dlt
from pyspark import pipelines as dp

dp.create_streaming_table(name="ordered_events")

@dp.append_flow(target="ordered_events", once=True, name="events_backfill")
def events_backfill():
    return spark.read.table("<catalog>.<schema>.historical_events")

@dp.foreach_batch_sink(name="events_export_sink")
def export_batch(batch_df, batch_id):
    batch_df.write.format("delta").mode("append").saveAsTable(
        "<catalog>.<schema>.exported_events"
    )

@dp.append_flow(
    target="events_export_sink", name="export_events", depends_on="events_backfill"
)
def export_events():
    return dlt.read_stream("ordered_events")

@dp.foreach_batch_sink(name="events_audit_sink")
def audit_batch(batch_df, batch_id):
    batch_df.write.format("delta").mode("append").saveAsTable(
        "<catalog>.<schema>.audited_events"
    )

@dp.append_flow(
    target="events_audit_sink", name="audit_events", depends_on="export_events"
)
def audit_events():
    return dlt.read_stream("ordered_events")
```

### Run a foreachBatch flow after a backfill in a continuous pipeline

In a continuous pipeline, a `foreachBatch` flow can be a successor, but not a predecessor. Its predecessor must be a one-time (`once`) flow. The following example processes the backfilled rows through a `foreachBatch` sink after the backfill finishes:

```python
import dlt
from pyspark import pipelines as dp

dp.create_streaming_table(name="backfilled_events")

@dp.append_flow(target="backfilled_events", once=True, name="events_backfill")
def events_backfill():
    return spark.read.table("<catalog>.<schema>.historical_events")

@dp.foreach_batch_sink(name="events_export_sink")
def export_batch(batch_df, batch_id):
    batch_df.write.format("delta").mode("append").saveAsTable(
        "<catalog>.<schema>.continuous_exported_events"
    )

@dp.append_flow(
    target="events_export_sink", name="export_events", depends_on="events_backfill"
)
def export_events():
    return dlt.read_stream("backfilled_events")
```

Do not add another flow with `depends_on="export_events"` to this continuous example. The export flow is not a one-time flow, so the pipeline rejects it as a predecessor with `DEPENDS_ON_PREDECESSOR_MUST_BE_ONCE`.
