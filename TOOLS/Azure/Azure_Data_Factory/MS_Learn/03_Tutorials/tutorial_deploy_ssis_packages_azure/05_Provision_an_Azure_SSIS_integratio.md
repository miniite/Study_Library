---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_packages_azure/05_Provision_an_Azure_SSIS_integratio"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provision the Azure-SSIS integration runtime in Azure Data Factory - Provision an Azure-SSIS integration runtime - Advanced settings page

[← Provision an Azure-SSIS integration runtime - Deployment settings page](<04_Provision_an_Azure_SSIS_integratio.md>) · [Provision an Azure-SSIS integration runtime - Connections pane →](<06_Provision_an_Azure_SSIS_integratio.md>) · section 5/7 of [Provision the Azure-SSIS integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to provision the Azure-SSIS integration runtime in Azure Data Factory so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On the **Advanced settings** page of **Integration runtime setup** pane, complete the following steps. 

   ![Advanced settings](<../../_media/advanced_settings_0c2edc.png>)

   1. For **Maximum Parallel Executions Per Node**, select the maximum number of packages to run concurrently per node in your integration runtime cluster. Only supported package numbers are displayed. Select a low number if you want to use more than one core to run a single large package that's compute or memory intensive. Select a high number if you want to run one or more small packages in a single core. 

   1. Select the **Customize your Azure-SSIS Integration Runtime with additional system configurations/component installations** check box to choose whether you want to add standard/express custom setups on your Azure-SSIS IR. For more information, see [Custom setup for an Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/how_to_configure_azure_ssis_ir_custom_setup/_index.md>).
   
   1. Select the **Select a VNet for your Azure-SSIS Integration Runtime to join, allow ADF to create certain network resources, and optionally bring your own static public IP addresses** check box to choose whether you want to join your Azure-SSIS IR to a virtual network.

      Select it if you use an Azure SQL Database server with IP firewall rules/virtual network service endpoints or a managed instance with private endpoint to host SSISDB, or if you require access to on-premises data without configuring a self-hosted IR. For more information, see [Create an Azure-SSIS IR in a virtual network](<../../08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime.md>). 
   
   1. Select the **Set up Self-Hosted Integration Runtime as a proxy for your Azure-SSIS Integration Runtime** check box to choose whether you want to configure a self-hosted IR as proxy for your Azure-SSIS IR. For more information, see [Set up a self-hosted IR as proxy](<../../08_Integration_Runtime_and_SSIS/self_hosted_integration_runtime_proxy_ssis/_index.md>).   

   1. Select **Continue**. 

On the **Summary** page of **Integration runtime setup** pane, review all provisioning settings, bookmark the recommended documentation links, and select **Create** to start the creation of your integration runtime. 

   > **Note**
   > Excluding any custom setup time, and SSIS IR is not using standard VNet injection, this process will finish within 5 minutes in most cases.
   >
   > If you use SSISDB, the Data Factory service will connect to your database server to prepare SSISDB. 
   > 
   > When you provision an Azure-SSIS IR, Access Redistributable and Azure Feature Pack for SSIS are also installed. These components provide connectivity to Excel files, Access files, and various Azure data sources, in addition to the data sources that built-in components already support. For more information about built-in/preinstalled components, see [Built-in/preinstalled components on Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/built_in_preinstalled_components_ssis_integra/_index.md>). For more information about additional components that you can install, see [Custom setups for Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/how_to_configure_azure_ssis_ir_custom_setup/_index.md>).
