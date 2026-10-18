---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/concepts_integration_runtime/02_Azure_integration_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integration runtime in Azure Data Factory - Azure integration runtime

[← Integration runtime types](<01_Integration_runtime_types.md>) · [Self-hosted integration runtime →](<03_Self_hosted_integration_runtime.md>) · section 2/6 of [Integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about the integration runtime in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An Azure integration runtime can:

- Run Data Flows in Azure 
- Run copy activities between cloud data stores
- Dispatch the following transform activities in a public network: 
   - .NET custom activity
   - Azure Function activity
   - Databricks Notebook/ Jar/ Python activity
   - Get Metadata activity
   - HDInsight Hive activity
   - HDInsight Pig activity
   - HDInsight MapReduce activity
   - HDInsight Spark activity
   - HDInsight Streaming activity
   - Lookup activity
   - Machine Learning Studio (classic) Batch Execution activity
   - Machine Learning Studio (classic) Update Resource activity
   - Stored Procedure activity
   - Validation activity
   - Web activity
   

### Azure IR network environment

Azure integration runtime supports connecting to data stores and compute services with publicly accessible endpoints. When you enable Managed Virtual Network, Azure integration runtime supports connecting to data stores by using Private Link in a private network environment. In Synapse, workspaces have options to limit outbound traffic from the IR [managed virtual network](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/security/synapse-workspace-managed-vnet). In Data Factory, all ports are opened for [outbound communications](<../../12_Security/managed_virtual_network_private_endpoint/06_Outbound_connection.md#outbound-communications-through-public-endpoint-from-a-data-factory-managed-virtual-network>). The Azure-SSIS IR can be integrated with your virtual network to provide [outbound communications](<../azure_ssis_integration_runtime_standard_virtu/_index.md>) controls.

### Azure IR compute resource and scaling

Azure integration runtime provides a fully managed, serverless compute in Azure. You don't have to worry about infrastructure provisioning, software installation, patching, or capacity scaling. In addition, you only pay for what you use.

Azure integration runtime provides the native compute to move data between cloud data stores in a secure, reliable, and high-performance manner. You can set how many data integration units to use on the copy activity, and the compute size of the Azure IR is elastically scaled up accordingly without requiring you to explicitly adjust the size of the Azure integration runtime. 

Activity dispatch is a lightweight operation to route the activity to the target compute service, so there's no need to scale up the compute size for this scenario.

For information about creating and configuring an Azure IR, see [How to create and configure Azure Integration Runtime](<../create_azure_integration_runtime.md>). 

> **Note**
> Azure integration runtime has properties related to Data Flow runtime, which defines the underlying compute infrastructure used to run the data flows.
