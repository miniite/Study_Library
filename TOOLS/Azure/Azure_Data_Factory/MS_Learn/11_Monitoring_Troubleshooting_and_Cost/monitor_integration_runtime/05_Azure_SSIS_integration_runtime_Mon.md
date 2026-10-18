---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/monitor_integration_runtime/05_Azure_SSIS_integration_runtime_Mon"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor an integration runtime in Azure Data Factory - Azure-SSIS integration runtime - Monitor the Azure-SSIS integration runtime in Azure portal

[← Azure-SSIS integration runtime - Monitor the Azure-SSIS integration runtime with Azure PowerShell](<04_Azure_SSIS_integration_runtime_Mon.md>) · [Azure-SSIS integration runtime - Monitor the Azure-SSIS integration runtime with Azure Monitor →](<06_Azure_SSIS_integration_runtime_Mon.md>) · section 5/8 of [Monitor an integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to monitor different types of integration runtime in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/monitor-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To monitor your Azure-SSIS IR in Azure portal, go to the **Integration runtimes** page of **Monitor** hub on ADF UI, where you can see all of your integration runtimes.

![Monitor all integration runtimes](<../../_media/monitor_integration_runtimes_28f6bb.png>)

Next, select the name of your Azure-SSIS IR to open its monitoring page, where you can see its overall/node-specific properties and statuses. On this page, depending on how you configure the general, deployment, and advanced settings of your Azure-SSIS IR, you'll find various informational/functional tiles.

The **TYPE** and **REGION** informational tiles show the type and region of your Azure-SSIS IR, respectively.

The **NODE SIZE** informational tile shows the SKU (SSIS edition_VM tier_VM series), number of CPU cores, and size of RAM per node for your Azure-SSIS IR. 

The **RUNNING / REQUESTED NODE(S)** informational tile compares the number of nodes currently running to the total number of nodes previously requested for your Azure-SSIS IR.

The **DUAL STANDBY PAIR / ROLE** informational tile shows the name of your dual standby Azure-SSIS IR pair that works in sync with Azure SQL Managed Instance failover group for business continuity and disaster recovery (BCDR) and the current primary/secondary role of your Azure-SSIS IR. When SSISDB failover occurs, your primary and secondary Azure-SSIS IRs will swap roles (see [Configuring your Azure-SSIS IR for BCDR](<../../08_Integration_Runtime_and_SSIS/configure_bcdr_azure_ssis_integration_runtime/_index.md>)).

The functional tiles are described in more details below.

![Monitor your Azure-SSIS IR](<../../_media/monitor_azure_ssis_integration_runtime_3e5cf5.png>)

#### STATUS tile

On the **STATUS** tile of your Azure-SSIS IR monitoring page, you can see its overall status, for example **Running** or **Stopped**. Selecting the **Running** status pops up a window with live **Stop** button to stop your Azure-SSIS IR. Selecting the **Stopped** status pops up a window with live **Start** button to start your Azure-SSIS IR. The pop-up window also has an **Execute SSIS package** button to auto-generate an ADF pipeline with Execute SSIS Package activity that runs on your Azure-SSIS IR (see [Running SSIS packages as Execute SSIS Package activities in ADF pipelines](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_ssis_activity/_index.md>)) and a **Resource ID** text box, from which you can copy your Azure-SSIS IR resource ID (`/subscriptions/YourAzureSubscription/resourcegroups/YourResourceGroup/providers/Microsoft.DataFactory/factories/YourADF/integrationruntimes/YourAzureSSISIR`). The suffix of your Azure-SSIS IR resource ID that contains your ADF and Azure-SSIS IR names forms a cluster ID that can be used to purchase additional premium/licensed SSIS components from independent software vendors (ISVs) and bind them to your Azure-SSIS IR (see [Installing premium/licensed components on your Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/how_to_develop_azure_ssis_ir_licensed_compone/_index.md>)).

![Monitor your Azure-SSIS IR - STATUS tile](<../../_media/monitor_azure_ssis_integration_runtime_s_cdc49e.png>)

#### SSISDB SERVER ENDPOINT tile

If you use Project Deployment Model where packages are stored in SSISDB hosted by your Azure SQL Database server or managed instance, you'll see the **SSISDB SERVER ENDPOINT** tile on your Azure-SSIS IR monitoring page (see [Configuring your Azure-SSIS IR deployment settings](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>)). On this tile, you can select a link designating your Azure SQL Database server or managed instance to pop up a window, where you can copy the server endpoint from a text box and use it when connecting from SSMS to deploy, configure, run, and manage your packages. On the pop-up window, you can also select the **See your Azure SQL Database or managed instance settings** link to reconfigure/resize your SSISDB in Azure portal.

![Monitor your Azure-SSIS IR - SSISDB tile](<../../_media/monitor_azure_ssis_integration_runtime_s_ccf0a6.png>)

#### PROXY / STAGING tile

If you download, install, and configure Self-Hosted IR (SHIR) as a proxy for your Azure-SSIS IR to access data on premises, you'll see the **PROXY / STAGING** tile on your Azure-SSIS IR monitoring page (see [Configuring SHIR as a proxy for your Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/self_hosted_integration_runtime_proxy_ssis/_index.md>)). On this tile, you can select a link designating your SHIR to open its monitoring page. You can also select another link designating your Azure Blob Storage for staging to reconfigure its linked service.

#### VALIDATE VNET / SUBNET tile

If you join your Azure-SSIS IR to a VNet, you'll see the **VALIDATE VNET / SUBNET** tile on your Azure-SSIS IR monitoring page (see [Joining your Azure-SSIS IR to a VNet](<../../08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/_index.md>)). On this tile, you can select a link designating your VNet and subnet to pop up a window, where you can copy your VNet resource ID (`/subscriptions/YourAzureSubscription/resourceGroups/YourResourceGroup/providers/Microsoft.Network/virtualNetworks/YourARMVNet`) and subnet name from text boxes, as well as validate your VNet and subnet configurations to ensure that the required inbound/outbound network traffic and management of your Azure-SSIS IR aren't obstructed.

![Monitor your Azure-SSIS IR - VALIDATE tile](<../../_media/monitor_azure_ssis_integration_runtime_v_514739.png>)

#### DIAGNOSE CONNECTIVITY tile

On the **DIAGNOSE CONNECTIVITY** tile of your Azure-SSIS IR monitoring page, you can select the **Test connection** link to pop up a window, where you can check the connections between your Azure-SSIS IR and relevant package/configuration/data stores, as well as management services, via their fully qualified domain name (FQDN)/IP address and designated port (see [Testing connections from your Azure-SSIS IR](<../ssis_integration_runtime_diagnose_connectivit.md>)).

![Monitor your Azure-SSIS IR - DIAGNOSE tile](<../../_media/monitor_azure_ssis_integration_runtime_d_5420ba.png>)

#### STATIC PUBLIC IP ADDRESSES tile

If you bring your own static public IP addresses for Azure-SSIS IR, you'll see the **STATIC PUBLIC IP ADDRESSES** tile on your Azure-SSIS IR monitoring page (see [Bringing your own static public IP addresses for Azure-SSIS IR](<../../08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_standard_virtu/_index.md>)). On this tile, you can select links designating your first/second static public IP addresses for Azure-SSIS IR to pop up a window, where you can copy their resource ID (`/subscriptions/YourAzureSubscription/resourceGroups/YourResourceGroup/providers/Microsoft.Network/publicIPAddresses/YourPublicIPAddress`) from a text box. On the pop-up window, you can also select the **See your first/second static public IP address settings** link to manage your first/second static public IP address in Azure portal.

![Monitor your Azure-SSIS IR - STATIC tile](<../../_media/monitor_azure_ssis_integration_runtime_s_cd61d3.png>)

#### PACKAGE STORES tile

If you use Package Deployment Model where packages are stored in file system/Azure Files/SQL Server database (MSDB) hosted by your Azure SQL Managed Instance and managed via Azure-SSIS IR package stores, you'll see the **PACKAGE STORES** tile on your Azure-SSIS IR monitoring page (see [Configuring your Azure-SSIS IR deployment settings](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>)). On this tile, you can select a link designating the number of package stores attached to your Azure-SSIS IR to pop up a window, where you can reconfigure the relevant linked services for your Azure-SSIS IR package stores on top of file system/Azure Files/MSDB hosted by your Azure SQL Managed Instance.

![Monitor your Azure-SSIS IR - PACKAGE tile](<../../_media/monitor_azure_ssis_integration_runtime_p_d3d258.png>)

#### ERROR(S) tile

If there are issues with the starting/stopping/maintenance/upgrade of your Azure-SSIS IR, you'll see an additional **ERROR(S)** tile on your Azure-SSIS IR monitoring page. On this tile, you can select a link designating the number of errors generated by your Azure-SSIS IR to pop up a window, where you can see those errors in more details and copy them to find the recommended solutions in our troubleshooting guide (see [Troubleshooting your Azure-SSIS IR](<../ssis_integration_runtime_management_troublesh/_index.md>)).

![Monitor your Azure-SSIS IR - ERROR tile](<../../_media/monitor_azure_ssis_integration_runtime_e_b6a81b.png>)
