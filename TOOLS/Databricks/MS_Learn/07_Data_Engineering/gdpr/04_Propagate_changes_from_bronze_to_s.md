---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/gdpr/04_Propagate_changes_from_bronze_to_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare your data for GDPR compliance - Propagate changes from bronze to silver and gold layers

[← Delete PII data from the bronze layer](<03_Delete_PII_data_from_the_bronze_la.md>) · [Example: GDPR and CCPA compliance for an e-commerce company →](<05_Example_GDPR_and_CCPA_compliance_f.md>) · section 4/5 of [Prepare your data for GDPR compliance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Handle GDPR and CCPA right-to-be-forgotten requests: delete PII from Delta Lake tables, materialized views, and streaming tables, then propagate deletes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr](https://learn.microsoft.com/en-us/azure/databricks/ldp/gdpr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After data is deleted in the bronze layer, you must propagate the changes to tables in the silver and gold layers.

### Materialized views: Automatically handle deletions

Materialized views automatically handle deletions in sources. Hence, you do not have to do anything special to ensure that a materialized view does not contain data that has been deleted from a source. You must refresh a materialized view and run maintenance to ensure that deletions are completely processed.

A materialized view always returns the correct result because it uses incremental computation if it is cheaper than full recomputation, but never at the cost of correctness. In other words, deleting data from a source could cause a materialized view to fully recompute.

![Diagram that illustrates how to automatically handle deletions.](<../../_media/gdpr_get_started_materialized_views_44c4_57c79d.png>)

### Streaming tables: Delete data and read streaming source using skipChangeCommits

Streaming tables process append-only data when they stream from Delta table sources. Any other operation, such as updating or deleting a record from a streaming source, is not supported and breaks the stream.

Note

For a more robust streaming implementation, stream from the change feeds of Delta tables instead, and handle updates and deletes in your processing code. See [Handle changes to source Delta Lake tables](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#stream-cdc).

![Diagram that illustrates how to handle deletions in sts.](<../../_media/gdpr_get_started_streaming_3001d9_0cccaa.png>)

Because streaming from Delta tables handles new data only, you must handle changes to data yourself. The recommended method is to: (1) delete data in the source Delta tables using DML, (2) delete data from the streaming table using DML, and then (3) update the streaming read to use `skipChangeCommits`. This flag indicates that the streaming table should skip anything other than inserts, such as updates or deletes.

![Diagram that illustrates a GDPR compliance method that uses skipChangeCommits.](<../../_media/gdpr_get_started_streaming_update_dcef97_411b16.png>)

Alternatively, you can (1) delete data from the source, then (2) fully refresh the streaming table. When you fully refresh a streaming table, it clears the table's streaming state and reprocesses all data again. Any upstream data source that is beyond its retention period (for example, a Kafka topic that ages out data after 7 days) won't be processed again, which could cause data loss. We recommend this option for streaming tables only in the scenario where historical data is available and processing it again won't be costly.

![Diagram that illustrates a GDPR compliance method that performs a full refresh on the st.](<../../_media/gdpr_get_started_streaming_full_refresh_ef6167.png>)
