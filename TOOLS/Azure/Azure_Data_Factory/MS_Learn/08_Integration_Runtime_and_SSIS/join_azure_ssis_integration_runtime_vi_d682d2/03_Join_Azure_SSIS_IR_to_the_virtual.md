---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_vi_d682d2/03_Join_Azure_SSIS_IR_to_the_virtual"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Join Azure-SSIS integration runtime to a virtual network via Azure portal - Join Azure-SSIS IR to the virtual network

[← Configure a classic virtual network](<02_Configure_a_classic_virtual_networ.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [Join Azure-SSIS integration runtime to a virtual network via Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to join Azure-SSIS integration runtime to a virtual network via Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui](https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you've configured an Azure Resource Manager/classic virtual network, you can join your Azure-SSIS IR to the virtual network:

1. Start Microsoft Edge or Google Chrome. Currently, only these web browsers support ADF UI. 

1. In the [Azure portal](https://portal.azure.com), under the **Azure Services** section, select **More Services** to see a list of all Azure services. In the **Filter services** search box, type **Data Factories**, and then choose **Data Factories** in the list of services that appear. 

   ![Screenshot of the All Services page on the Azure portal filtered for Data Factories.](<../../_media/portal_find_data_factories_f45246.png>)

   ![List of data factories](<../../_media/data_factories_list_d8498e.png>)

1. Select your data factory with the Azure-SSIS IR in the list. You see the home page for your data factory. Select the **Open Azure Data Factory Studio** tile. Azure Data Factory Studio will open on a separate tab. 

   ![Data factory home page](<../../_media/data_factory_home_page_754b0a.png>)

1. In Azure Data Factory Studio, select the **Manage** tab on the far left, and then switch to the **Integration Runtimes** tab.  If your Azure-SSIS IR is running, hover over it in the list to find and select the **Stop** button, as shown below. You can't edit your Azure-SSIS IR until you stop it. 

   ![Stop the IR](<../../_media/stop_ir_button_91f651.png>)

1. After your Azure-SSIS IR is stopped, select it in the **Integration Runtimes** list to edit it. 

1. On the **Edit integration runtime** pane, advance through the **General settings** and **Deployment settings** pages by selecting the **Continue** button.

1. On the **Advanced settings** page, complete the following steps.

   ![Advanced settings with a virtual network](<../../_media/advanced_settings_vnet_bca21b.png>)

   1. Select the **Select a VNet for your Azure-SSIS Integration Runtime to join, allow ADF to create certain network resources, and optionally bring your own static public IP addresses** check box. 

   1. For **Subscription**, select the Azure subscription that has your virtual network.

   1. For **Location**, the same location of your integration runtime is selected.

   1. For **Type**, select the type of your virtual network: **Azure Resource Manager Virtual Network**/classic virtual network. We recommend that you select **Azure Resource Manager Virtual Network**, because classic virtual network will be deprecated soon.

   1. For **VNet Name**, select the name of your virtual network. It should be the same one used to configure a virtual network service endpoint/private endpoint for your Azure SQL Database server that hosts SSISDB. Or it should be the same one joined by your Azure SQL Managed Instance that hosts SSISDB. Or it should be the same one connected to your on-premises network. Otherwise, it can be any virtual network to bring your own static public IP addresses for Azure-SSIS IR.

   1. For **Subnet Name**, select the name of subnet for your virtual network. It should be the same one used to configure a virtual network service endpoint for your Azure SQL Database server that hosts SSISDB. Or it should be a different subnet from the one joined by your Azure SQL Managed Instance that hosts SSISDB. Otherwise, it can be any subnet to bring your own static public IP addresses for Azure-SSIS IR.

   1. For **VNet injection method**, select the method of your virtual network injection: **Express**/**Standard**. 
   
      To compare these methods, see the [Compare the standard and express virtual network injection methods](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) article. 
   
      If you select **Express**, see the [Express virtual network injection method](<../azure_ssis_integration_runtime_express_virtua/_index.md>) article. 
      
      If you select **Standard**, see the [Standard virtual network injection method](<../azure_ssis_integration_runtime_standard_virtu/_index.md>) article.  With this method, you can also:

      1. Select the **Bring static public IP addresses for your Azure-SSIS Integration Runtime** check box to choose whether you want to bring your own static public IP addresses for Azure-SSIS IR, so you can allow them on the firewall of your data stores.

         If you select the check box, complete the following steps.

         1. For **First static public IP address**, select the first static public IP address that [meets the requirements](<../azure_ssis_integration_runtime_standard_virtu/_index.md>) for your Azure-SSIS IR. If you don't have any, click the **Create new** link to create static public IP addresses on Azure portal and then click the refresh button here, so you can select them.
	  
         1. For **Second static public IP address**, select the second static public IP address that [meets the requirements](<../azure_ssis_integration_runtime_standard_virtu/_index.md>) for your Azure-SSIS IR. If you don't have any, click the **Create new** link to create static public IP addresses on Azure portal and then click the refresh button here, so you can select them.

   1. Select **VNet Validation**. If the validation is successful, select **Continue**. 

1. On the **Summary** page, review all settings for your Azure-SSIS IR and then select **Update**.

1. Start your Azure-SSIS IR by selecting the **Start** button in **Actions** column for your Azure-SSIS IR. It takes about 5/20-30 minutes to start your Azure-SSIS IR that joins a virtual network with express/standard injection method, respectively.
