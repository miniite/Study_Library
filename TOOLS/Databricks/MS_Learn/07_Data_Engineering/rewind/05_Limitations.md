---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/rewind/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rewind and replay a pipeline - Limitations

[← After a rewind](<04_After_a_rewind.md>) · [overview ↑](<_index.md>) · section 5/5 of [Rewind and replay a pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Rewind restores a Lakeflow pipeline to an earlier point in time so that you can fix a problem and reprocess only the affected data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind](https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Rewind cannot restore a pipeline to a point before a full refresh.
- Rewind points are kept for 7 days, and a rewind fails if the table history or source data needed to reach the point has already been removed, for example by `VACUUM` or short source retention. See [How far back you can rewind](#how-far-back-you-can-rewind).
- Real-time mode is not supported.
- Kinesis, Pulsar, Google Pub/Sub, and custom sources built with the DSv2 or Python data source APIs are not supported as sources.
- External sinks and custom sinks are not supported, including sinks defined with `create_sink()`. See [Use sinks in pipelines](<../ldp_sinks.md>).
- Streaming tables that use a row filter or a column mask cannot be rewound. See [Manually apply row filters and column masks](<../../27_Unity_Catalog/manually_apply/_index.md>).
- Stateful rewind requires the RocksDB state store, which pipelines use by default. A rewind fails for a flow configured with a different state store.
- Some AUTO CDC streaming tables need a refresh before they can be rewound. The pipeline notifies you when you request the rewind.
- Materialized views might fully recompute rather than incrementally refresh after a rewind. See [Incremental refresh for materialized views](<../incremental_refresh/_index.md>).
- Rewind covers one pipeline and does not coordinate with external readers or other pipelines reading the same tables.
- Rewind does not restore pipeline code, pipeline configuration, or Unity Catalog object metadata such as tags and grants.

## Additional resources

- [Recover a pipeline from streaming checkpoint failure](<../recover_streaming/_index.md>)
- [Full refresh for streaming tables](<../full_refresh_st.md>)
- [How do pipelines refresh?](<../refresh.md>)
- [Run a pipeline update](<../updates/_index.md>)
- [Work with table history](<../../21_Tables/history/_index.md>)
