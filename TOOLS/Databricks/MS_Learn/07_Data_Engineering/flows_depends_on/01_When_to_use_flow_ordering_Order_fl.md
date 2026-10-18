---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_depends_on/01_When_to_use_flow_ordering_Order_fl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Order pipeline flow execution with depends_on - When to use flow ordering + Order flows with depends\_on

[← overview](<_index.md>) · [Order foreachBatch flows →](<02_Order_foreachBatch_flows.md>) · section 1/3 of [Order pipeline flow execution with depends_on](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Use depends\_on to order flows in Lakeflow pipelines, so a flow starts only after other flows finish, such as draining a backfill before a live stream starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-depends-on); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to use flow ordering

The primary use case is draining historical data before switching to a live source while preserving streaming state, such as migrating a table from a batch backfill to a live Apache Kafka source.

Reading both sources at the same time does not work well: the bounded backfill holds back the watermark, which delays state eviction and windowed results. Draining the backfill first, and then starting the live stream, avoids this. Flow ordering sequences the two.

Flow ordering also supports other patterns:

- Strictly ordering several backfills into the same table.
- Phased pipelines, such as an initial load, then a catch-up, then a live feed.
- Sequencing flows that write to *different* tables but must run in a set order.

`depends_on` is available on the `@dp.append_flow` and `@dp.update_flow` decorators in the Python pipelines API. It accepts a single flow name or a list of flow names. With a list, every named flow must complete before the dependent flow starts.

The following example drains a one-time backfill into the `events` streaming table, and then starts a live Kafka stream into the same table only after the backfill finishes:

```python
from pyspark import pipelines as dp

dp.create_streaming_table(name="events")

# Drain the historical backfill first.
@dp.append_flow(target="events", once=True, name="events_backfill")
def events_backfill():
    return spark.read.table("historical_events")

# Start the live stream only after the backfill completes.
@dp.append_flow(target="events", name="events_live", depends_on="events_backfill")
def events_live():
    return (
        spark.readStream.format("kafka")
        .option("kafka.bootstrap.servers", "<server>:<port>")
        .option("subscribe", "events")
        .load()
    )
```

To wait on more than one predecessor, pass a list. The following example runs two backfills in parallel and starts the live stream only after both complete:

```python
@dp.append_flow(target="events", once=True, name="backfill_2024")
def backfill_2024():
    return spark.read.table("events_2024")

@dp.append_flow(target="events", once=True, name="backfill_2025")
def backfill_2025():
    return spark.read.table("events_2025")

@dp.append_flow(
    target="events",
    name="events_live",
    depends_on=["backfill_2024", "backfill_2025"],
)
def events_live():
    return spark.readStream.format("kafka").option("subscribe", "events").load()
```

To order backfills one after another instead of in parallel, chain `depends_on` across them:

```python
@dp.append_flow(target="events", once=True, name="backfill_2024")
def backfill_2024():
    return spark.read.table("events_2024")

@dp.append_flow(
    target="events", once=True, name="backfill_2025", depends_on="backfill_2024"
)
def backfill_2025():
    return spark.read.table("events_2025")
```
