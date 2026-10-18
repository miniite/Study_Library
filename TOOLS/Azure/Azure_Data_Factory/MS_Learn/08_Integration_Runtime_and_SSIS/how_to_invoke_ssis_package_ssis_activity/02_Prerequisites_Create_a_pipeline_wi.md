---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssis_activity/02_Prerequisites_Create_a_pipeline_wi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run an SSIS package with the Execute SSIS Package activity in Azure portal - Prerequisites + Create a pipeline with an Execute SSIS Package activity - General tab

[← Prerequisites + Create a pipeline with an Execute SSIS Package activity](<01_Prerequisites_Create_a_pipeline_wi.md>) · [Prerequisites + Create a pipeline with an Execute SSIS Package activity - Settings tab →](<03_Prerequisites_Create_a_pipeline_wi.md>) · section 2/8 of [Run an SSIS package with the Execute SSIS Package activity in Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - This article describes how to run a SQL Server Integration Services (SSIS) package in an Azure Data Factory pipeline by using the Execute SSIS Package activity and the Azure Data Factory Studio portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On the **General** tab of Execute SSIS Package activity, complete the following steps.

![Set properties on the General tab](<../../_media/ssis_activity_general_56e81c.png>)

   1. For **Name**, enter the name of your Execute SSIS Package activity.

   1. For **Description**, enter the description of your Execute SSIS Package activity.

   1. For **Timeout**, enter the maximum amount of time your Execute SSIS Package activity can run. Default is 7 days, format is D.HH:MM:SS.

   1. For **Retry**, enter the maximum number of retry attempts for your Execute SSIS Package activity.

   1. For **Retry interval**, enter the number of seconds between each retry attempt for your Execute SSIS Package activity. Default is 30 seconds.

   1. Select the **Secure output** check box to choose whether you want to exclude the output of your Execute SSIS Package activity from logging.

   1. Select the **Secure input** check box to choose whether you want to exclude the input of your Execute SSIS Package activity from logging.
