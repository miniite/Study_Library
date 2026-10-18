---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_schedule_azure_ssis_integration_runtim/03_Prerequisites_Create_and_schedule"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Start and stop an Azure-SSIS integration runtime on a schedule - Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Test run your pipelines

[← Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Create your pipelines](<02_Prerequisites_Create_and_schedule.md>) · [Prerequisites + Create and schedule Data Factory pipelines that start and stop an Azure-SSIS IR - Schedule your pipelines →](<04_Prerequisites_Create_and_schedule.md>) · section 3/9 of [Start and stop an Azure-SSIS integration runtime on a schedule](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - This article describes how to schedule starting and stopping an Azure-SSIS integration runtime by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/how-to-schedule-azure-ssis-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Select **Test Run** on the toolbar for each pipeline. On the bottom pane, the **Output** tab lists pipeline runs.

   ![Screenshot that shows the button for running a test and the list of pipeline runs.](<../../_media/test_run_output_6b9cae.png>)

2. To test the third pipeline, you can use SQL Server Management Studio if you store your SSIS package in the SSIS catalog (SSISDB). In the **Connect to Server** window, do the following actions:

    1. For **Server name**, enter **&lt;your server name&gt;.database.windows.net**.
    2. Select **Options >>**.
    3. For **Connect to database**, select **SSISDB**.
    4. Select **Connect**.
    5. Expand **Integration Services Catalogs** > **SSISDB** > your folder > **Projects** > your SSIS project > **Packages**.
    6. Right-click the specified SSIS package to run, and then select **Reports** > **Standard Reports** > **All Executions**.
    7. Verify that the package ran.

   ![Screenshot that shows verification of an SSIS package run.](<../../_media/verify_ssis_package_run_a3dc65.png>)
