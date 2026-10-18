---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/processing_guarantees/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Processing guarantees in Lakeflow pipelines - Limitations

[← How it works](<02_How_it_works.md>) · [overview ↑](<_index.md>) · section 3/3 of [Processing guarantees in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Understand idempotency and where Lakeflow pipelines give you exactly-once processing by default, versus the edges where you must add idempotent writes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/processing-guarantees); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Exactly-once processing applies to managed Delta-to-Delta flows. Treat the following edges as at-least-once and add explicit deduplication or idempotent-write logic there:

- **`foreach_batch_sink` and custom external writes.** Spark guarantees a batch is *attempted* at least once, but a batch retried after a partial write can leave some rows visible twice in the external system. Make the external write idempotent, for example by upserting on a natural key or writing a batch ID the receiver can deduplicate on.
- **Kafka as a sink.** Kafka topics don't support transactional exactly-once writes the way Delta does, so a retried micro-batch writing to Kafka can produce duplicate messages. If downstream consumers are sensitive to duplicates, dedupe on the consumer side, for example by event ID.
- **Custom Python data sources used as sources.** Whether reads are exactly-once depends on whether your source implementation correctly reports and resumes from offsets. If it doesn't track offsets, treat it as at-least-once and dedupe downstream with `dropDuplicates` on an event ID or by relying on `AUTO CDC`'s key-based upsert semantics.

As a rule of thumb, if your entire pipeline is Delta-to-Delta (streaming tables and materialized views reading and writing Delta tables through managed flows), you already have exactly-once. The moment you add a `foreach_batch_sink`, a non-Delta sink, or an unverified custom source, treat that specific edge as at-least-once and add idempotent-write or deduplication logic there.

## Additional resources

- [Best practices for Lakeflow pipelines](<../best_practices/_index.md>)
- [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>)
- [Recover a pipeline from streaming checkpoint failure](<../recover_streaming/_index.md>)
- [Sinks in Lakeflow pipelines](<../sinks.md>)
- [Streaming tables](<../streaming_tables.md>)
