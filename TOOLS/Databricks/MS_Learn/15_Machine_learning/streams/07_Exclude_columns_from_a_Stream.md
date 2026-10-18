---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams/07_Exclude_columns_from_a_Stream"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream - Exclude columns from a Stream

[← Ingestion and backfill](<06_Ingestion_and_backfill.md>) · [Manage streams →](<08_Manage_streams.md>) · section 7/8 of [Set up a Stream](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `excluded_columns` to drop specific columns from a Stream that you don't want to ingest. An excluded column is not written to the ingestion table and cannot be referenced by a feature or used in training.

Specify each column using dot notation into the message key or value, such as `value.user.email` or `key.account_id`. These columns are dropped from the decoded `key` and `value` across ingestion, backfill, and materialization. If a path points to a struct, all of its nested fields are dropped as well (for example, `value.address` also drops `value.address.city` and `value.address.zip`).

```python
stream = client.create_stream(
    name="my_catalog.my_schema.my_stream",
    # ...source, connection, schema, and ingestion config...
    excluded_columns=["value.user.email", "value.user.ssn"],
)
```

When using direct schemas, the excluded column must already exist in the key or value schema, or `create_stream` fails. When using a schema registry, you can exclude a column before it exists. An excluded column also can't be a deduplication column, because deduplication columns are required to identify duplicate rows. Any feature that references an excluded column (for example, as an entity, timeseries, or input) fails to be created.

You can change a Stream's excluded columns after creation with `update_stream`, on both direct schema and schema registry-backed Streams. See  [Update a stream](#update-a-stream) for more details.
