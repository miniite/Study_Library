---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and stop an Azure-SSIS integration runtime on a schedule

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes how to schedule starting and stopping an Azure-SSIS integration runtime by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article describes how to schedule the starting and stopping of an Azure-SQL Server Integration Services (SSIS) integration runtime (IR) by using Azure Data Factory and Azure Synapse Analytics. An Azure-SSIS IR is a compute resource that's dedicated for running SSIS packages.

A cost is associated with running an Azure-SSIS IR. You typically want to run your IR only when you need to run SSIS packages in Azure and stop your IR when you don't need it anymore. You can use Data Factory, the Azure portal page for Azure Synapse Analytics pipelines, or Azure PowerShell to [manually start or stop your IR](<../../11_Monitoring_Troubleshooting_and_Cost/manage_azure_ssis_integration_runtime.md>).

Alternatively, you can create web activities in Data Factory or Azure Synapse Analytics pipelines to start and stop your IR on a schedule. For example, you can start it in the morning before running your daily ETL workloads and stop it in the afternoon after the workloads are done.

You can also chain an Execute SSIS Package activity between two web activities that start and stop your IR. Your IR will then start and stop on demand, before or after your package execution. For more information about the Execute SSIS Package activity, see [Run an SSIS package with the Execute SSIS Package activity in the Azure portal](<../how_to_invoke_ssis_package_ssis_activity/_index.md>).

## Sections (read in order)

1. [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR](<01_Prerequisites_Create_and_schedule.md>)
2. [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Create your pipelines](<02_Prerequisites_Create_and_schedule.md>)
3. [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Test run your pipelines](<03_Prerequisites_Create_and_schedule.md>)
4. [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Schedule your pipelines](<04_Prerequisites_Create_and_schedule.md>)
5. [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Monitor your pipelines and triggers in the Azure portal](<05_Prerequisites_Create_and_schedule.md>)
6. [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Monitor your pipelines and triggers by using PowerShell](<06_Prerequisites_Create_and_schedule.md>)
7. [Create and schedule an Azure Automation runbook that starts and stops an Azure-SSIS IR](<07_Create_and_schedule_an_Azure_Autom.md>)
8. [Create schedules for your runbook to start and stop an Azure-SSIS IR](<08_Create_schedules_for_your_runbook.md>)
9. [Related content](<09_Related_content.md>)
