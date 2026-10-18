---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_virtual_network/03_Join_Azure_SSIS_IR_to_the_virtual"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Azure-SSIS integration runtime to join a virtual network - Join Azure-SSIS IR to the virtual network

[← Configure a virtual network](<02_Configure_a_virtual_network.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [Configure Azure-SSIS integration runtime to join a virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to configure Azure-SSIS integration runtime to join a virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you've configured a virtual network, you can join your Azure-SSIS IR to the virtual network:

1. Start Microsoft Edge or Google Chrome. Currently, only these web browsers support ADF UI.

1. In [Azure portal](https://portal.azure.com), on the left-hand-side menu, select **Data factories**. If you don't see **Data factories** on the menu, select **More services**, and then in the **INTELLIGENCE + ANALYTICS** section, select **Data factories**.

   ![List of data factories](<../../_media/data_factories_list_d8498e.png>)

1. Select your ADF with Azure-SSIS IR in the list. You see the home page for your ADF. Select the **Open Azure Data Factory Studio** tile. You see ADF UI on a separate tab.

   ![Data factory home page](<../../_media/data_factory_home_page_754b0a.png>)

1. In ADF UI, switch to the **Edit** tab, select **Connections**, and switch to the **Integration Runtimes** tab.

   ![&quot;Integration runtimes&quot; tab](<../../_media/integration_runtimes_tab_b0d700.png>)

1. If your Azure-SSIS IR is running, in the **Integration Runtimes** list, in the **Actions** column, select the **Stop** button for your Azure-SSIS IR. You can't edit your Azure-SSIS IR until you stop it.

   ![Stop the IR](<../../_media/stop_ir_button_91f651.png>)

1. In the **Integration Runtimes** list, in the **Actions** column, select your Azure-SSIS IR to edit it.

1. On the **Integration runtime setup** pane, advance through the **General settings** and **Deployment settings** pages by selecting the **Next** button.

1. On the **Advanced settings** page, complete the following steps.

   ![Advanced settings for express virtual network injection](<../../_media/advanced_settings_vnet_express_6fc6c4.png>)

   1. Select the **Select a VNet for your Azure-SSIS Integration Runtime to join, allow ADF to create certain network resources, and optionally bring your own static public IP addresses** check box.

   1. For **Subscription**, select the Azure subscription that has your virtual network.

   1. For **Location**, the same location of your integration runtime is selected.

   1. For **Type**, select the type of your virtual network: **Azure Resource Manager Virtual Network**/classic virtual network. We recommend that you select **Azure Resource Manager Virtual Network**, because classic virtual network will be deprecated soon.

   1. For **VNet Name**, select the name of your virtual network. It should be the same one used to configure a virtual network service endpoint/private endpoint for your Azure SQL Database server that hosts SSISDB. Or it should be the same one joined by your Azure SQL Managed Instance that hosts SSISDB. Or it should be the same one connected to your on-premises network.

   1. For **Subnet Name**, select the name of subnet for your virtual network. It should be the same one used to configure a virtual network service endpoint for your Azure SQL Database server that hosts SSISDB. Or it should be a different subnet from the one joined by your Azure SQL Managed Instance that hosts SSISDB.

   1. For **VNet injection method**, select **Express** for express virtual network injection.

   1. Select **VNet Validation**. If the validation is successful, select **Continue**.

1. On the **Summary** page, review all settings for your Azure-SSIS IR and then select **Update**.

1. Start your Azure-SSIS IR by selecting the **Start** button in **Actions** column for your Azure-SSIS IR. It takes about 5 minutes to start your Azure-SSIS IR that joins a virtual network with express injection method.
