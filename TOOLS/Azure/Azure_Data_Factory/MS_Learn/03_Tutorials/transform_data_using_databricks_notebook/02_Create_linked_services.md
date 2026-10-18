---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/transform_data_using_databricks_notebook/02_Create_linked_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory - Create linked services

[← Prerequisites + Create a data factory](<01_Prerequisites_Create_a_data_factor.md>) · [Create a pipeline →](<03_Create_a_pipeline.md>) · section 2/4 of [Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how you can use the Databricks Notebook Activity in an Azure data factory to run a Databricks notebook against the databricks jobs cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you author a Databricks linked service. This linked service contains the connection information to the Databricks cluster:

### Create an Azure Databricks linked service

1.  On the home page, switch to the **Manage** tab in the left panel.

    ![Screenshot showing the Manage tab.](<../../_media/get_started_page_manage_button_3cc59a.png>)

1.  Select **Linked services** under **Connections**, and then select **+ New**.
    
    ![Screenshot showing how to create a new connection.](<../../_media/databricks_notebook_activity_image_6_3c0cc0.png>)

1.  In the **New linked service** window, select **Compute** &gt; **Azure Databricks**, and then select **Continue**.
    
    ![Screenshot showing how to specify a Databricks linked service.](<../../_media/databricks_notebook_activity_image_7_be1281.png>)

1.  In the **New linked service** window, complete the following steps:
    
    1.  For **Name**, enter ***AzureDatabricks\_LinkedService***.
    
    1.  Select the appropriate **Databricks workspace** that you'll run your notebook in.

    1.  For **Select cluster**, select **New job cluster**.
    
    1.  For **Databricks Workspace URL**, the information should be autopopulated.

    1.  For **Authentication type**, if you select  **Access Token**, generate it from Azure Databricks workplace. You can find the steps [here](https://docs.databricks.com/administration-guide/access-control/tokens.html). For **Managed  service identity** and  **User Assigned Managed Identity**,  grant **Contributor role** to both identities  in Azure Databricks resource's *Access control* menu. 

    1.  For **Cluster version**, select the version you want to use.

    1.  For **Cluster node type**, select **Standard\_D3\_v2** under **General Purpose (HDD)** category for this tutorial. 
    
    1.  For **Workers**, enter **2**.
    
    1.  Select **Create**.

        ![Screenshot showing the configuration of the new Azure Databricks linked service.](<../../_media/new_databricks_linked_service_6de8e5.png>)
