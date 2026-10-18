---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/data_migration_guidance_netezza_azure_sqldw/01_Performance"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure - Performance

[← overview](<_index.md>) · [Solution architecture →](<02_Solution_architecture.md>) · section 1/4 of [Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use Azure Data Factory to migrate data from an on-premises Netezza server to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw](https://learn.microsoft.com/en-us/azure/data-factory/data-migration-guidance-netezza-azure-sqldw); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory offers a serverless architecture that allows parallelism at various levels. If you're a developer, this means you can build pipelines to fully use both network and database bandwidth to maximize data movement throughput for your environment.

![Performance diagram](<../../_media/performance_dbe370.png>)

The preceding diagram can be interpreted as follows:

- A single copy activity can take advantage of scalable compute resources. When you use Azure Integration Runtime, you can specify [up to 256 DIUs](<../../05_Connectors_and_Data_Movement/copy_activity_performance/_index.md>) for each copy activity in a serverless manner. With a self-hosted integration runtime (self-hosted IR), you can manually scale up the machine or scale out to multiple machines ([up to four nodes](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/07_High_availability_and_scalability.md#high-availability-and-scalability>)), and a single copy activity distributes its partition across all nodes. 

- A single copy activity reads from and writes to the data store by using multiple threads. 

- Azure Data Factory control flow can start multiple copy activities in parallel. For example, it can start them by using a [For Each loop](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_for_each_activity/_index.md>). 

For more information, see [Copy activity performance and scalability guide](<../../05_Connectors_and_Data_Movement/copy_activity_performance/_index.md>).

## Resilience

Within a single copy activity run, Azure Data Factory has a built-in retry mechanism, which enables it to handle a certain level of transient failures in the data stores or in the underlying network.

With Azure Data Factory copy activity, when you copy data between source and sink data stores, you have two ways to handle incompatible rows. You can either abort and fail the copy activity or continue to copy the rest of the data by skipping the incompatible data rows. In addition, to learn the cause of the failure, you can log the incompatible rows in Azure Blob storage or Azure Data Lake Store, fix the data on the data source, and retry the copy activity.

## Network security

By default, Azure Data Factory transfers data from the on-premises Netezza server to an Azure storage account or Azure Synapse Analytics database by using an encrypted connection over Hypertext Transfer Protocol Secure (HTTPS). HTTPS provides data encryption in transit and prevents eavesdropping and man-in-the-middle attacks.

Alternatively, if you don't want data to be transferred over the public internet, you can help achieve higher security by transferring data over a private peering link via Azure Express Route. 

The next section discusses how to achieve higher security.
