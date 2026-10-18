---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime_portal/04_Provision_an_Azure_SSIS_integratio"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure-SSIS integration runtime via Azure portal - Provision an Azure-SSIS integration runtime - Advanced settings page

[← Provision an Azure-SSIS integration runtime - Deployment settings page](<03_Provision_an_Azure_SSIS_integratio.md>) · [Provision an Azure-SSIS integration runtime - Connections pane →](<05_Provision_an_Azure_SSIS_integratio.md>) · section 4/7 of [Create an Azure-SSIS integration runtime via Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to create an Azure-SSIS integration runtime in Azure Data Factory via Azure portal so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On the **Advanced settings** page of **Integration runtime setup** pane, complete the following steps.

   ![Advanced settings](<../../_media/advanced_settings_0c2edc.png>)

   1. For **Maximum Parallel Executions Per Node**, select the maximum number of packages to run concurrently per node in your integration runtime cluster. Only supported package numbers are displayed. Select a low number if you want to use more than one core to run a single large package that's compute or memory intensive. Select a high number if you want to run one or more small packages in a single core.

   1. Select the **Customize your Azure-SSIS Integration Runtime with additional system configurations/component installations** check box to choose whether you want to add standard/express custom setups on your Azure-SSIS IR. For more information, see [Custom setup for an Azure-SSIS IR](<../how_to_configure_azure_ssis_ir_custom_setup/_index.md>).

      If you select the check box, complete the following steps.

      ![Advanced settings with custom setups](<../../_media/advanced_settings_custom_a2ab30.png>)
   
      1. For **Custom setup container SAS URI**, enter the SAS URI of your container where you store scripts and associated files for standard custom setups.

      1. For **Express custom setup**, select **New** to open the **Add express custom setup** panel and then select any types under the **Express custom setup type** dropdown menu, e.g. **Run cmdkey command**, **Add environment variable**, **Install licensed component**, etc.

         If you select the **Install licensed component** type, you can then select any integrated components from our ISV partners under the **Component name** dropdown menu and if required, enter the product license key/upload the product license file that you purchased from them into the **License key**/**License file** box.
  
         Your added express custom setups will appear on the **Advanced settings** page. To remove them, you can select their check boxes and then select **Delete**.

   1. Select the **Select a VNet for your Azure-SSIS Integration Runtime to join, allow ADF to create certain network resources, and optionally bring your own static public IP addresses** check box to choose whether you want to join your Azure-SSIS IR to a virtual network. 

      Select it if you use Azure SQL Database server configured with a virtual network service endpoint/IP firewall rule/private endpoint or Azure SQL Managed Instance that joins a virtual network to host SSISDB, or if you require access to on-premises data (that is, you have on-premises data sources/destinations in your SSIS packages) without configuring a self-hosted IR. For more information, see [Join Azure-SSIS IR to a virtual network](<../join_azure_ssis_integration_runtime_virtual_n/_index.md>). 

      If you select the check box, complete the following steps.

      ![Advanced settings with a virtual network](<../../_media/advanced_settings_vnet_bca21b.png>)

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

   1. Select the **Set up Self-Hosted Integration Runtime as a proxy for your Azure-SSIS Integration Runtime** check box to choose whether you want to configure a self-hosted IR as proxy for your Azure-SSIS IR. For more information, see [Set up a self-hosted IR as proxy](<../self_hosted_integration_runtime_proxy_ssis/_index.md>). 

      If you select the check box, complete the following steps.

      ![Advanced settings with a self-hosted IR](<../../_media/advanced_settings_shir_cae17f.png>)

      1. For **Self-Hosted Integration Runtime**, select your existing self-hosted IR as a proxy for Azure-SSIS IR.

      1. For **Staging Storage Linked Service**, select your existing Azure Blob storage linked service or create a new one for staging.

      1. For **Staging Path**, specify a blob container in your selected Azure Blob storage account or leave it empty to use a default one for staging.

   1. Select **VNet Validation**. If the validation is successful, select **Continue**. 

On the **Summary** page, review all settings for your Azure-SSIS IR, bookmark the recommended documentation links, and select **Finish** to start the creation of your integration runtime.

> **Note**
> Excluding any custom setup time, this process should finish within 5 minutes. But it might take 20-30 minutes for the Azure-SSIS IR to join a virtual network with standard injection method.
>
> If you use SSISDB, the Data Factory service will connect to your database server to prepare SSISDB. It also configures permissions and settings for your virtual network, if specified, and joins your Azure-SSIS IR to the virtual network.
>
> When you provision an Azure-SSIS IR, Access Redistributable and Azure Feature Pack for SSIS are also installed. These components provide connectivity to Excel files, Access files, and various Azure data sources, in addition to the data sources that built-in components already support. For more information about built-in/preinstalled components, see [Built-in/preinstalled components on Azure-SSIS IR](<../built_in_preinstalled_components_ssis_integra/_index.md>). For more information about additional components that you can install, see [Custom setups for Azure-SSIS IR](<../how_to_configure_azure_ssis_ir_custom_setup/_index.md>).
