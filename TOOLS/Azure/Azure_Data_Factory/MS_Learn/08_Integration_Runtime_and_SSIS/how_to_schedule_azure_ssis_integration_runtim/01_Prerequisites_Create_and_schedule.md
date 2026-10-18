---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim/01_Prerequisites_Create_and_schedule"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and stop an Azure-SSIS integration runtime on a schedule - Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR

[← overview](<_index.md>) · [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Create your pipelines →](<02_Prerequisites_Create_and_schedule.md>) · section 1/9 of [Start and stop an Azure-SSIS integration runtime on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - This article describes how to schedule starting and stopping an Azure-SSIS integration runtime by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

To implement this walkthrough, you need:

- An instance of Azure Data Factory. If you don't have one provisioned, follow the steps in [Quickstart: Create a data factory by using the Azure portal and Azure Data Factory Studio](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal).

- An Azure-SSIS IR. If you don't have one provisioned, follow the instructions in [Provision the Azure-SSIS integration runtime in Azure Data Factory](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>).

> **Note**
> This section is not supported for Azure-SSIS in Azure Synapse Analytics with [data exfiltration protection](https://learn.microsoft.com/en-us/azure/synapse-analytics/security/workspace-data-exfiltration-protection) enabled.

This section shows you how to use web activities in Data Factory pipelines to start and stop your Azure-SSIS IR on a schedule, or to start and stop it on demand. You'll create three pipelines:

- The first pipeline contains a web activity that starts your Azure-SSIS IR.
- The second pipeline contains a web activity that stops your Azure-SSIS IR.
- The third pipeline contains an Execute SSIS Package activity chained between two web activities that start and stop your Azure-SSIS IR.

After you create and test those pipelines, you can create a trigger that defines a schedule for running a pipeline. For example, you can create two triggers. The first one is scheduled to run daily at 6 AM and is associated with the first pipeline. The second one is scheduled to run daily at 6 PM and is associated with the second pipeline. In this way, you have a period from 6 AM to 6 PM every day when your IR is running, ready to run your daily ETL workloads.  

If you create a third trigger that's scheduled to run daily at midnight and is associated with the third pipeline, that pipeline will run at midnight every day. It will start your IR just before package execution, and then run your package. It will immediately stop your IR just after package execution, so your IR won't run idly.
