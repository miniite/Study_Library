---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssis_activity/01_Prerequisites_Create_a_pipeline_wi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run an SSIS package with the Execute SSIS Package activity in Azure portal - Prerequisites + Create a pipeline with an Execute SSIS Package activity

[← overview](<_index.md>) · [Prerequisites + Create a pipeline with an Execute SSIS Package activity - General tab →](<02_Prerequisites_Create_a_pipeline_wi.md>) · section 1/8 of [Run an SSIS package with the Execute SSIS Package activity in Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - This article describes how to run a SQL Server Integration Services (SSIS) package in an Azure Data Factory pipeline by using the Execute SSIS Package activity and the Azure Data Factory Studio portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity](https://learn.microsoft.com/en-us/azure/data-factory/how-to-invoke-ssis-package-ssis-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Create an Azure-SSIS integration runtime (IR) if you don't have one already by following the step-by-step instructions in the [Tutorial: Provisioning Azure-SSIS IR](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>).

In this step, you use the Data Factory UI or app to create a pipeline. You add an Execute SSIS Package activity to the pipeline and configure it to run your SSIS package. 

**Azure Data Factory**
1. On your Data Factory overview or home page in the Azure portal, select the **Open Azure Data Factory Studio** tile to start the Data Factory UI or app in a separate tab. 

   

   On the home page, select **Orchestrate**. 

   ![Screenshot that shows the Orchestrate button on the Azure Data Factory home page.](<../../_media/orchestrate_button_c5e887.png>)

**Synapse Analytics**

Navigate to the Integrate tab in Synapse Studio (represented by the pipeline icon), then create a new pipeline.

![Screenshot of shows the steps to create a new pipeline using Synapse Studio.](<../../_media/create_pipeline_with_ui_synapse_ddc47d.png>)

---

1. In the **Activities** toolbox, search for **SSIS**. Then drag an **Execute SSIS Package** activity to the pipeline designer surface. 

   ![Drag an Execute SSIS Package activity to the designer surface](<../../_media/ssis_activity_designer_e17b50.png>) 

   Select the Execute SSIS Package activity object to configure its **General**, **Settings**, **SSIS Parameters**, **Connection Managers**, and **Property Overrides** tabs.
