---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_hybrid_copy_powershell/04_Install_the_integration_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Copy data from a SQL Server database to Azure Blob storage - Install the integration runtime

[← Create a self-hosted integration runtime](<03_Create_a_self_hosted_integration_r.md>) · [Create linked services →](<05_Create_linked_services.md>) · section 4/8 of [Tutorial: Copy data from a SQL Server database to Azure Blob storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to copy data from an on-premises data store to the Azure cloud by using a self-hosted integration runtime in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Download [Azure Data Factory Integration Runtime](https://www.microsoft.com/download/details.aspx?id=39717) on a local Windows machine, and then run the installation.

1. In the **Welcome to Microsoft Integration Runtime Setup** wizard, select **Next**.  

1. In the **End-User License Agreement** window, accept the terms and license agreement, and select **Next**.

1. In the **Destination Folder** window, select **Next**.

1. In the **Ready to install Microsoft Integration Runtime** window, select **Install**.

1. In the **Completed the Microsoft Integration Runtime Setup** wizard, select **Finish**.

1. In the **Register Integration Runtime (Self-hosted)** window, paste the key you saved in the previous section, and then select **Register**.

    ![Register integration runtime](<../../_media/register_integration_runtime_58b0c6.png>)

1. In the **New Integration Runtime (Self-hosted) Node** window, select **Finish**.

    ![New Integration Runtime Node window](<../../_media/new_integration_runtime_node_page_77d060.png>)

 1. When the self-hosted integration runtime is registered successfully, the following message is displayed:

    ![Registered successfully](<../../_media/registered_successfully_6908ff.png>)

1. In the **Register Integration Runtime (Self-hosted)** window, select **Launch Configuration Manager**.

1. When the node is connected to the cloud service, the following message is displayed:

    ![Node is connected](<../../_media/node_is_connected_128190.png>)

1. Test the connectivity to your SQL Server database by doing the following:

    a. In the **Configuration Manager** window, switch to the **Diagnostics** tab.

    b. In the **Data source type** box, select **SqlServer**.

    c. Enter the server name.

    d. Enter the database name.

    e. Select the authentication mode.

    f. Enter the username.

    g. Enter the password that's associated with the username.

    h. To confirm that integration runtime can connect to the SQL Server, select **Test**.  
    ![Connectivity succeeded](<../../_media/config_manager_diagnostics_tab_ee77e1.png>)

    If the connection is successful, a green checkmark icon is displayed. Otherwise, you'll receive an error message associated with the failure. Fix any issues, and ensure that the integration runtime can connect to your SQL Server instance.

    Note all the preceding values for later use in this tutorial.
