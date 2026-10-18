---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/concepts_integration_runtime/04_Azure_SSIS_integration_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integration runtime in Azure Data Factory - Azure-SSIS integration runtime

[← Self-hosted integration runtime](<03_Self_hosted_integration_runtime.md>) · [Integration runtime location →](<05_Integration_runtime_location.md>) · section 4/6 of [Integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about the integration runtime in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To lift and shift existing SSIS workload, you can create an Azure-SSIS IR to natively execute SSIS packages. 

### Azure-SSIS IR network environment

The Azure-SSIS IR can be provisioned in either public network or private network. On-premises data access is supported by joining Azure-SSIS IR to a virtual network that is connected to your on-premises network. 

### Azure-SSIS IR compute resource and scaling

The Azure-SSIS IR is a fully managed cluster of Azure VMs dedicated to run your SSIS packages. You can bring your own Azure SQL Database or SQL Managed Instance for the catalog of SSIS projects/packages (SSISDB). You can scale up the power of the compute by specifying node size and scale it out by specifying the number of nodes in the cluster. You can manage the cost of running your Azure-SSIS integration runtime by stopping and starting it as your requirements demand.

For more information, see [How to create and configure the Azure-SSIS IR](<../create_azure_ssis_integration_runtime.md>). Once created, you can deploy and manage your existing SSIS packages with little to no change using familiar tools such as SQL Server Data Tools (SSDT) and SQL Server Management Studio (SSMS), just like using SSIS on-premises.

For more information about the Azure-SSIS runtime, see the following articles: 

- [Tutorial: deploy SSIS packages to Azure](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>). This article provides step-by-step instructions to create an Azure-SSIS IR and uses an Azure SQL Database to host the SSIS catalog. 
- [How to: Create an Azure-SSIS integration runtime](<../create_azure_ssis_integration_runtime.md>). This article expands on the tutorial and provides instructions on using SQL Managed Instance and joining the IR to a virtual network. 
- [Monitor an Azure-SSIS IR](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_integration_runtime/03_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>). This article shows you how to retrieve information about an Azure-SSIS IR and provides descriptions of statuses in the returned information. 
- [Manage an Azure-SSIS IR](<../../11_Monitoring_Troubleshooting_and_Cost/manage_azure_ssis_integration_runtime.md>). This article shows you how to stop, start, or remove an Azure-SSIS IR. It also shows you how to scale out your Azure-SSIS IR by adding more nodes to the IR. 
- [Join an Azure-SSIS IR to a virtual network](<../join_azure_ssis_integration_runtime_virtual_n/_index.md>). This article provides conceptual information about joining an Azure-SSIS IR to an Azure virtual network. It also provides steps to use the Azure portal to configure a virtual network and join an Azure-SSIS IR to it.
