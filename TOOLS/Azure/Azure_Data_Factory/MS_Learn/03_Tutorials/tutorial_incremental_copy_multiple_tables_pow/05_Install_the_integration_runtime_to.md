---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_pow/05_Install_the_integration_runtime_to"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell - Install the integration runtime tool

[← Create a self-hosted integration runtime](<04_Create_a_self_hosted_integration_r.md>) · [Create linked services →](<06_Create_linked_services.md>) · section 5/13 of [Incrementally load data from multiple tables in SQL Server to Azure SQL Database using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/13)** - In this tutorial, you create an Azure Data Factory with a pipeline that loads delta data from multiple tables in a SQL Server database to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. If you already have the integration runtime on your machine, uninstall it by using **Add or Remove Programs**. 

2. [Download](https://www.microsoft.com/download/details.aspx?id=39717) the self-hosted integration runtime on a local Windows machine. Run the installation.

3. On the **Welcome to Microsoft Integration Runtime Setup** page, select **Next**.

4. On the **End-User License Agreement** page, accept the terms and license agreement, and select **Next**.

5. On the **Destination Folder** page, select **Next**.

6. On the **Ready to install Microsoft Integration Runtime** page, select **Install**.

7. On the **Completed the Microsoft Integration Runtime Setup** page, select **Finish**.

8. On the **Register Integration Runtime (Self-hosted)** page, paste the key you saved in the previous section, and select **Register**. 

    ![Register the integration runtime](<../../_media/register_integration_runtime_688f2e.png>)

9. On the **New Integration Runtime (Self-hosted) Node** page, select **Finish**. 

10. When the self-hosted integration runtime is registered successfully, you see the following message:

    ![Registered successfully](<../../_media/registered_successfully_7ed1c1.png>)

14. On the **Register Integration Runtime (Self-hosted)** page, select **Launch Configuration Manager**.

15. When the node is connected to the cloud service, you see the following page:

    ![Node is connected page](<../../_media/node_is_connected_e8fee2.png>)

16. Now, test the connectivity to your SQL Server database.

    ![Diagnostics tab](<../../_media/config_manager_diagnostics_tab_8a7059.png>)   

    a. On the **Configuration Manager** page, go to the **Diagnostics** tab.

    b. Select **SqlServer** for the data source type.

    c. Enter the server name.

    d. Enter the database name.

    e. Select the authentication mode.

    f. Enter the user name.

    g. Enter the password that's associated with for the user name.

    h. Select **Test** to confirm that the integration runtime can connect to SQL Server. If the connection is successful, you see a green check mark. If the connection is not successful, you see an error message. Fix any issues, and ensure that the integration runtime can connect to SQL Server.    

    > **Note**
    > Make a note of the values for authentication type, server, database, user, and password. You use them later in this tutorial.
