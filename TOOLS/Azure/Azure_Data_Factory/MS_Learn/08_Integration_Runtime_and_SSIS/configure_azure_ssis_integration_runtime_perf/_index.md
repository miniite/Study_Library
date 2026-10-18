---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/configure_azure_ssis_integration_runtime_perf"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/configure-azure-ssis-integration-runtime-performance"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the Azure-SSIS Integration Runtime for high performance

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/configure-azure-ssis-integration-runtime-performance)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure the properties of the Azure-SSIS Integration Runtime for high performance
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/configure-azure-ssis-integration-runtime-performance](https://learn.microsoft.com/en-us/azure/data-factory/configure-azure-ssis-integration-runtime-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article describes how to configure an Azure-SSIS Integration Runtime (IR) for high performance. The Azure-SSIS IR allows you to deploy and run SQL Server Integration Services (SSIS) packages in Azure. For more information about Azure-SSIS IR, see [Integration runtime](<../concepts_integration_runtime/04_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>) article. For information about deploying and running SSIS packages on Azure, see [Lift and shift SQL Server Integration Services workloads to the cloud](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-lift-shift-ssis-packages-overview).

> **Important**
> This article contains performance results and observations from in-house testing done by members of the SSIS development team. Your results may vary. Do your own testing before you finalize your configuration settings, which affect both cost and performance.

## Sections (read in order)

1. [Properties to configure](<01_Properties_to_configure.md>)
2. [AzureSSISNodeSize](<02_AzureSSISNodeSize.md>)
3. [AzureSSISMaxParallelExecutionsPerNode](<03_AzureSSISMaxParallelExecutionsPerN.md>)
4. [SSISDBPricingTier](<04_SSISDBPricingTier.md>)
