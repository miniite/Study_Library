---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime_portal/01_Provision_an_Azure_SSIS_integratio"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure-SSIS integration runtime via Azure portal - Provision an Azure-SSIS integration runtime

[← overview](<_index.md>) · [Provision an Azure-SSIS integration runtime - General settings page →](<02_Provision_an_Azure_SSIS_integratio.md>) · section 1/7 of [Create an Azure-SSIS integration runtime via Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to create an Azure-SSIS integration runtime in Azure Data Factory via Azure portal so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Azure Data Factory**

Create your data factory via the Azure portal, follow the step-by-step instructions in [Create a data factory via the UI](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal#create-a-data-factory). Select **Pin to dashboard** while doing so, to allow quick access after its creation. 

After your data factory is created, open its overview page in the Azure portal. Select the **Author & Monitor** tile to open its **Let's get started** page on a separate tab. There, you can continue to create your Azure-SSIS IR. 

On the home page, select the **Configure SSIS** tile to open the **Integration runtime setup** pane.

   ![Screenshot that shows the ADF home page.](<../../_media/get_started_page_c2ecf8.png>)

   The **Integration runtime setup** pane has three pages where you successively configure general, deployment, and advanced settings.

**Azure Synapse**

1. On the home page of the Azure Synapse UI, select the Manage tab from the leftmost pane.

   ![Screenshot of the home page Manage button.](<../../_media/get_started_page_manage_button_synapse_f9736a.png>)

1. Select **Integration runtimes** on the left pane, and then select **+New**.

   ![Screenshot of create an integration runtime.](<../../_media/manage_new_integration_runtime_synapse_b61bab.png>)

1. On the following page, select **Azure-SSIS** to create an SSIS IR, and then select **Continue**.
   ![Screenshot of create an SSIS IR.](<../../_media/new_sssis_integration_runtime_synapse_7b472a.png>)

---
