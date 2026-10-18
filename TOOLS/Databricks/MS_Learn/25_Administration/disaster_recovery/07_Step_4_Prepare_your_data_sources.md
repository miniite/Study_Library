---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disaster_recovery/07_Step_4_Prepare_your_data_sources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disaster recovery - Step 4: Prepare your data sources

[← Step 3: Prep workspaces and do a one-time copy](<06_Step_3_Prep_workspaces_and_do_a_on.md>) · [Step 5: Implement and test your solution →](<08_Step_5_Implement_and_test_your_sol.md>) · section 7/8 of [Disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Design and operate a cross-region disaster recovery plan for Azure Databricks workspaces, covering concepts, strategies, tooling, and test procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks can process a large variety of data sources using batch processing or data streams.

Batch processing from data sources

### Batch processing from data sources

Batch data usually resides in a source you can replicate or deliver to another region.

For example, data often uploads to cloud storage on a schedule. In DR mode, point those uploads at your secondary-region storage and update workloads to read from and write to that storage.

Data streams

### Data streams

Processing a data stream is a bigger challenge. Streaming data can be ingested from various sources, processed, and sent to a streaming solution:

- Message queue such as Kafka
- Database change data capture stream
- File-based continuous processing
- File-based scheduled processing, also known as trigger once

In all of these cases, you must configure your data sources to handle DR mode and to use your secondary deployment in your secondary region.

A stream writer stores a checkpoint with information about the data that has been processed. This checkpoint can contain a data location (usually cloud storage) that has to be modified to a new location to ensure a successful restart of the stream. For example, the `source` subfolder under the checkpoint might store the file-based cloud folder.

This checkpoint must be replicated in a timely manner. Consider synchronization of the checkpoint interval with any new cloud replication solution.

The checkpoint update is a function of the writer and therefore applies to data stream ingestion or processing and storing on another streaming source.

For streaming workloads, ensure that checkpoints are configured in customer-managed storage so that they can be replicated to the secondary region for workload resumption from the point of last failure. You might also choose to run the secondary streaming process in parallel to the primary process.
