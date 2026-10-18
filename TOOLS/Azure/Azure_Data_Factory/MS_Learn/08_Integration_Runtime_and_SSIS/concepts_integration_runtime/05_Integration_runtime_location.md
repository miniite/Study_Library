---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/concepts_integration_runtime/05_Integration_runtime_location"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integration runtime in Azure Data Factory - Integration runtime location

[← Azure-SSIS integration runtime](<04_Azure_SSIS_integration_runtime.md>) · [Determining which IR to use →](<06_Determining_which_IR_to_use.md>) · section 5/6 of [Integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about the integration runtime in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Relationship between factory location and IR location

When you create an instance of Data Factory or a Synapse workspace, you need to specify its location. The metadata for the instance is stored here, and triggering of the pipeline is initiated from here. Metadata is only stored in the chosen region and isn't stored in other regions.

Meanwhile, a pipeline can access data stores and compute services in other Azure regions to move data between data stores or process data using compute services. This behavior is realized through the [globally available IR](https://azure.microsoft.com/global-infrastructure/services/) to ensure data compliance, efficiency, and reduced network egress costs.

The IR location defines the location of its back-end compute, and where the data movement, activity dispatching, and SSIS package execution are performed. The IR location can be different from the location of the Data Factory it belongs to. 

### Azure IR location

You can set the location region of an Azure IR, in which case the activity execution or dispatch happens in the selected region.

The default is to autoresolve the Azure IR in the public network. With this option:

- For copy activity, a best effort is made to automatically detect your sink data store's location, then use the IR in either the same region, if available, or the closest one in the same geography, otherwise; if the sink data store's region isn't detectable, the IR in the instance's region is used instead.

  For example, a Data Factory or Synapse workspace was created in East US, 
  
  - When you copy data to an Azure Blob in West US, if the blob is detected to be in the West US region, the copy activity is executed on the IR in West US; if region detection fails, the copy activity is executed on the IR in East US.
  - When you copy data to Salesforce, for which the region isn't detectable, the copy activity is executed on the IR in East US.

  >**Tip**
  >If you have strict data compliance requirements and need to ensure that data doesn't leave a certain geography, you can explicitly create an Azure IR in a certain region and point the linked service to this IR by using the ConnectVia property. For example, if you want to copy data from a blob in UK South to an Azure Synapse workspace in UK South and want to ensure data doesn't leave the UK, create an Azure IR in UK South and link both linked services to this IR.

- For Lookup/GetMetadata/Delete activity execution (Pipeline activities), transformation activity dispatching (External activities), and authoring operations (test connection, browse folder list and table list, and preview data), the IR in the same region as the Data Factory or Synapse workspace is used.

- For Data Flow, the IR in the Data Factory or Synapse workspace region is used. 

  > **Tip**
  > A best practice is to ensure data flows run in the same region as your corresponding data stores when possible. You can either achieve this with autoresolve for the Azure IR (if the data store location is the same as the Data Factory or Synapse workspace location), or by creating a new Azure IR instance in the same region as your data stores and then executing the data flows on it. 

If you enable Managed Virtual Network with autoresolve for the Azure IR, the IR in the Data Factory or Synapse workspace region is used. 

You can monitor which IR location takes effect during activity execution in pipeline activity monitoring view in the Data Factory Studio or Synapse Studio, or in the activity monitoring payload.

### Self-hosted IR location

The self-hosted IR is logically registered to the Data Factory or Synapse workspace, and you provide the compute used to support its functionalities. Therefore there's no explicit location property for self-hosted IR. 

When used to perform data movement, the self-hosted IR extracts data from the source and writes into the destination.

### Azure-SSIS IR location

> **Note**
> Azure-SSIS integration runtimes aren't currently supported in Synapse pipelines.

Selecting the right location for your Azure-SSIS IR is essential to achieve high performance in your extract-transform-load (ETL) workflows.

- The location of your Azure-SSIS IR doesn't need to be the same as the location of your Data Factory, but it should be the same as the location of your own Azure SQL Database or SQL Managed Instance where SSISDB is located. This way, your Azure-SSIS integration runtime can easily access the SSISDB without incurring excessive traffic between different locations.
- If you don't have an existing SQL Database or SQL Managed Instance, but you have on-premises data sources/destinations, you should create a new Azure SQL Database or SQL Managed Instance in the same location of a virtual network connected to your on-premises network. This way, you can create your Azure-SSIS IR using the new Azure SQL Database or SQL Managed Instance, and join that virtual network. Everything is in the same location, minimizing data movement and associated costs, while maximizing performance.
- If the location of your existing Azure SQL Database or SQL Managed Instance isn't the same as the location of a virtual network connected to your on-premises network, first create your Azure-SSIS IR using an existing Azure SQL Database or SQL Managed Instance and join another virtual network in the same location. Then configure a virtual network to virtual network connection between the different locations.

The following diagram shows the location settings for Data Factory and its integration runtimes:

![Diagram that shows the location settings for Data Factory and its integration runtimes.](<../../_media/integration_runtime_location_80cc2d.png>)
