---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_integration_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor an integration runtime in Azure Data Factory

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to monitor different types of integration runtime in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).
  
**Integration runtime** is the compute infrastructure used by Azure Data Factory (ADF) to provide various data integration capabilities across different network environments. There are three types of integration runtimes offered by Data Factory:

- Azure integration runtime
- Self-hosted integration runtime
- Azure-SQL Server Integration Services (SSIS) integration runtime

To get the status of an instance of integration runtime (IR), run the following PowerShell command: 

```powershell
Get-AzDataFactoryV2IntegrationRuntime -DataFactoryName MyDataFactory -ResourceGroupName MyResourceGroup -Name MyAzureIR -Status
``` 

The cmdlet returns different information for different types of integration runtime. This article explains the properties and statuses for each type of integration runtime.

## Sections (read in order)

1. [Azure integration runtime](<01_Azure_integration_runtime.md>)
2. [Self-hosted integration runtime](<02_Self_hosted_integration_runtime.md>)
3. [Azure-SSIS integration runtime](<03_Azure_SSIS_integration_runtime.md>)
4. [Azure-SSIS integration runtime - Monitor the Azure-SSIS integration runtime with Azure PowerShell](<04_Azure_SSIS_integration_runtime_Mon.md>)
5. [Azure-SSIS integration runtime - Monitor the Azure-SSIS integration runtime in Azure portal](<05_Azure_SSIS_integration_runtime_Mon.md>)
6. [Azure-SSIS integration runtime - Monitor the Azure-SSIS integration runtime with Azure Monitor](<06_Azure_SSIS_integration_runtime_Mon.md>)
7. [Azure-SSIS integration runtime - More info about the Azure-SSIS integration runtime](<07_Azure_SSIS_integration_runtime_Mor.md>)
8. [Related content](<08_Related_content.md>)
