---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/data_migration_guidance_hdfs_azure_storage/01_Performance"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Data Factory to migrate data from an on-premises Hadoop cluster to Azure Storage - Performance

[← overview](<_index.md>) · [Resilience →](<02_Resilience.md>) · section 1/4 of [Use Azure Data Factory to migrate data from an on-premises Hadoop cluster to Azure Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use Azure Data Factory to migrate data from on-premises Hadoop cluster to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage](https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-hdfs-azure-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Data Factory DistCp mode, throughput is the same as if you use the DistCp tool independently. Data Factory DistCp mode maximizes the capacity of your existing Hadoop cluster. You can use DistCp for large inter-cluster or intra-cluster copying. 

DistCp uses MapReduce to effect its distribution, error handling and recovery, and reporting. It expands a list of files and directories into input for task mapping. Each task copies a file partition that's specified in the source list. You can use Data Factory integrated with DistCp to build pipelines to fully utilize your network bandwidth, storage IOPS, and bandwidth to maximize data movement throughput for your environment.  

Data Factory native integration runtime mode also allows parallelism at different levels. You can use parallelism to fully utilize your network bandwidth, storage IOPS, and bandwidth to maximize data movement throughput:

- A single copy activity can take advantage of scalable compute resources. With a self-hosted integration runtime, you can manually scale up the machine or scale out to multiple machines  ([up to four nodes](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>)). A single copy activity  partitions its file set across all nodes. 
- A single copy activity reads from and writes to the data store by using multiple threads. 
- Data Factory control flow can start multiple copy activities in parallel. For example, you can use a [For Each loop](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_for_each_activity/_index.md>). 

For more information, see the [copy activity performance guide](<../../05_Connectors_and_Data_Movement/copy_activity_performance/_index.md>).
