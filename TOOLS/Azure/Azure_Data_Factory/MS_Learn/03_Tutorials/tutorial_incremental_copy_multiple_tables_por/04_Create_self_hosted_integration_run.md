---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_por/04_Create_self_hosted_integration_run"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal - Create self-hosted integration runtime

[← Create a data factory](<03_Create_a_data_factory.md>) · [Create linked services →](<05_Create_linked_services.md>) · section 4/11 of [Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - In this tutorial, you create an Azure data factory with a pipeline that loads delta data from multiple tables in a SQL Server database to a database in Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As you are moving data from a data store in a private network (on-premises) to an Azure data store, install a self-hosted integration runtime (IR) in your on-premises environment. The self-hosted IR moves data between your private network and Azure. 

1. On the home page of Azure Data Factory UI, select the [Manage tab](<../../13_Authoring_Deployment_and_Scenarios/author_management_hub.md>) from the leftmost pane.

   ![The home page Manage button](<../../_media/get_started_page_manage_button_3cc59a.png>)

1. Select **Integration runtimes** on the left pane, and then select **+New**.

   ![Create an integration runtime](<../../_media/manage_new_integration_runtime_5fdd0e.png>)

1. In the **Integration Runtime Setup** window, select **Perform data movement and dispatch activities to external computes**, and click **Continue**. 

1. Select **Self-Hosted**, and click **Continue**. 
1. Enter **MySelfHostedIR** for **Name**, and click **Create**. 

1. Click **Click here to launch the express setup for this computer** in the **Option 1: Express setup** section. 

   ![Click Express setup link](<../../_media/click_express_setup_85a189.png>)
1. In the **Integration Runtime (Self-hosted) Express Setup** window, click **Close**. 

   ![Integration runtime setup - successful](<../../_media/integration_runtime_setup_successful_3c05cf.png>)
1. In the Web browser, in the **Integration Runtime Setup** window, click **Finish**. 

 
1. Confirm that you see **MySelfHostedIR** in the list of integration runtimes.
