---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssis_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run an SSIS package with the Execute SSIS Package activity in Azure portal

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes how to run a SQL Server Integration Services (SSIS) package in an Azure Data Factory pipeline by using the Execute SSIS Package activity and the Azure Data Factory Studio portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article describes how to run a SQL Server Integration Services (SSIS) package in an Azure Data Factory pipeline by using the Execute SSIS Package activity in Azure Data Factory and Synapse Pipelines portal.

## Sections (read in order)

1. [Prerequisites + Create a pipeline with an Execute SSIS Package activity](<01_Prerequisites_Create_a_pipeline_wi.md>)
2. [Prerequisites + Create a pipeline with an Execute SSIS Package activity - General tab](<02_Prerequisites_Create_a_pipeline_wi.md>)
3. [Prerequisites + Create a pipeline with an Execute SSIS Package activity - Settings tab](<03_Prerequisites_Create_a_pipeline_wi.md>)
4. [Prerequisites + Create a pipeline with an Execute SSIS Package activity - SSIS Parameters tab](<04_Prerequisites_Create_a_pipeline_wi.md>)
5. [Prerequisites + Create a pipeline with an Execute SSIS Package activity - Connection Managers tab](<05_Prerequisites_Create_a_pipeline_wi.md>)
6. [Prerequisites + Create a pipeline with an Execute SSIS Package activity - Property Overrides tab](<06_Prerequisites_Create_a_pipeline_wi.md>)
7. [Run the pipeline](<07_Run_the_pipeline.md>)
8. [Monitor the pipeline](<08_Monitor_the_pipeline.md>)
