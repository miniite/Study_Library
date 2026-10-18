---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_troubleshooting/01_Performance_tuning_tips"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot copy activity performance - Performance tuning tips

[← overview](<_index.md>) · [Understand copy activity execution details →](<02_Understand_copy_activity_execution.md>) · section 1/6 of [Troubleshoot copy activity performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about how to troubleshoot copy activity performance in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In some scenarios, when you run a copy activity, you see **"Performance tuning tips"** at the top as shown in the prior image. The tips tell you the bottleneck identified by the service for this particular copy run, along with suggestion on how to boost copy throughput. Try making the recommended change, then run the copy again.

As a reference, currently the performance tuning tips provide suggestions for the following cases:

| Category              | Performance tuning tips                                      |
| --------------------- | ------------------------------------------------------------ |
| Data store specific   | Loading data into **Azure Synapse Analytics**: suggest using PolyBase or COPY statement if it's not used. |
| &nbsp;                | Copying data from/to **Azure SQL Database**: when DTU is under high utilization, suggest upgrading to higher tier. |
| &nbsp;                | Copying data from/to **Azure Cosmos DB**: when RU is under high utilization, suggest upgrading to larger RU. |
|                       | Copying data from **SAP Table**: when copying large amount of data, suggest using SAP connector's partition option to enable parallel load and increase the max partition number. |
| &nbsp;                | Ingesting data from **Amazon Redshift**: suggest using UNLOAD if it's not used. |
| Data store throttling | If many read/write operations are throttled by the data store during copy, suggest checking and increase the allowed request rate for the data store, or reduce the concurrent workload. |
| Integration  runtime  | If you use a **Self-hosted Integration Runtime (IR)** and copy activity waits long in the queue until the IR has available resource to execute, suggest scaling out/up your IR. |
| &nbsp;                | If you use an **Azure Integration Runtime** that is in a not optimal region resulting in slow read/write, suggest configuring to use an IR in another region. |
| Fault tolerance       | If you configure fault tolerance and skipping incompatible rows results in slow performance, suggest ensuring source and sink data are compatible. |
| Staged copy           | If staged copy is configured but not helpful for your source-sink pair, suggest removing it. |
| Resume                | When copy activity is resumed from last failure point but you happen to change the DIU setting after the original run, note the new DIU setting doesn't take effect. |
