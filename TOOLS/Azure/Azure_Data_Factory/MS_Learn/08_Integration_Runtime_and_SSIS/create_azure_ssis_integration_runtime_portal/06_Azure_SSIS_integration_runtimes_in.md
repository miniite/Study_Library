---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime_portal/06_Azure_SSIS_integration_runtimes_in"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure-SSIS integration runtime via Azure portal - Azure SSIS integration runtimes in the portal

[← Provision an Azure-SSIS integration runtime - Connections pane](<05_Provision_an_Azure_SSIS_integratio.md>) · [Related content →](<07_Related_content.md>) · section 6/7 of [Create an Azure-SSIS integration runtime via Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to create an Azure-SSIS integration runtime in Azure Data Factory via Azure portal so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In the Azure Data Factory UI, switch to the **Manage** tab and then switch to the **Integration runtimes** tab on the **Connections** pane to view existing integration runtimes in your data factory.

   ![View existing IRs](<../../_media/view_azure_ssis_integration_runtimes_7aa278.png>)

1. Select **New** to create a new Azure-SSIS IR and open the **Integration runtime setup** pane.

   ![Integration runtime via menu](<../../_media/edit_connections_new_integration_runtime_098fc8.png>)

1. In the **Integration runtime setup** pane, select the **Lift-and-shift existing SSIS packages to execute in Azure** tile, and then select **Continue**.

   ![Specify the type of integration runtime](<../../_media/integration_runtime_setup_options_7288e7.png>)

1. For the remaining steps to set up an Azure-SSIS IR, see the [Provision an Azure SSIS integration runtime](#provision-an-azure-ssis-integration-runtime) section.
