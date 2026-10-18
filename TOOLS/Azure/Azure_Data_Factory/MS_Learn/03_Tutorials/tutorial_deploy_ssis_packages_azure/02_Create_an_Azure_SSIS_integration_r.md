---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_packages_azure/02_Create_an_Azure_SSIS_integration_r"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provision the Azure-SSIS integration runtime in Azure Data Factory - Create an Azure-SSIS integration runtime

[← Prerequisites](<01_Prerequisites.md>) · [Provision an Azure-SSIS integration runtime - General settings page →](<03_Provision_an_Azure_SSIS_integratio.md>) · section 2/7 of [Provision the Azure-SSIS integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to provision the Azure-SSIS integration runtime in Azure Data Factory so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### From the Data Factory overview

1. On the home page, select the **Configure SSIS** tile. 

   ![Screenshot that shows the Azure Data Factory home page.](<../../_media/configure_ssis_button_7cb38d.png>)

1. For the remaining steps to set up an Azure-SSIS IR, see the [Provision an Azure-SSIS integration runtime](#provision-an-azure-ssis-integration-runtime) section. 

### From the authoring UI

1. In the Azure Data Factory UI, switch to the **Manage** tab, and then switch to the **Integration runtimes** tab to view existing integration runtimes in your data factory. 

   ![Selections for viewing existing IRs](<../../_media/view_azure_ssis_integration_runtimes_7aa278.png>)

1. Select **New** to create an Azure-SSIS IR and open the **Integration runtime setup** pane. 

   ![Integration runtime via menu](<../../_media/edit_connections_new_integration_runtime_098fc8.png>)

1. In the **Integration runtime setup** pane, select the **Lift-and-shift existing SSIS packages to execute in Azure** tile, and then select **Continue**.

   ![Specify the type of integration runtime](<../../_media/integration_runtime_setup_options_7288e7.png>)

1. For the remaining steps to set up an Azure-SSIS IR, see the [Provision an Azure-SSIS integration runtime](#provision-an-azure-ssis-integration-runtime) section.
