---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_por/03_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal - Create a data factory

[← Prerequisites](<02_Prerequisites.md>) · [Create self-hosted integration runtime →](<04_Create_self_hosted_integration_run.md>) · section 3/11 of [Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - In this tutorial, you create an Azure data factory with a pipeline that loads delta data from multiple tables in a SQL Server database to a database in Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Launch **Microsoft Edge** or **Google Chrome** web browser. Currently, Data Factory UI is supported only in Microsoft Edge and Google Chrome web browsers.
2. On the top menu, select **Create a resource** > **Analytics** > **Data Factory** :
   
   ![Data Factory selection in the &quot;New&quot; pane](<../../_media/new_azure_data_factory_menu_f661a4.png>)

3. In the **New data factory** page, enter **ADFMultiIncCopyTutorialDF** for the **name**. 
 
   The name of the Azure Data Factory must be **globally unique**. If you see a red exclamation mark with the following error, change the name of the data factory (for example, yournameADFIncCopyTutorialDF) and try creating again. See [Data Factory - Naming Rules](<../../04_Core_Concepts/naming_rules.md>) article for naming rules for Data Factory artifacts.
  
   `Data factory name "ADFIncCopyTutorialDF" is not available`

4. Select your Azure **subscription** in which you want to create the data factory. 
5. For the **Resource Group**, do one of the following steps:
     
    - Select **Use existing**, and select an existing resource group from the drop-down list. 
    - Select **Create new**, and enter the name of a resource group.   
    To learn about resource groups, see [Using resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview).  
6. Select **V2** for the **version**.
7. Select the **location** for the data factory. Only locations that are supported are displayed in the drop-down list. The data stores (Azure Storage, Azure SQL Database, etc.) and computes (HDInsight, etc.) used by data factory can be in other regions.
8. Click **Create**.      
9. After the creation is complete, you see the **Data Factory** page as shown in the image.
   
    

10. Select **Open** on the **Open Azure Data Factory Studio** tile to launch the Azure Data Factory user interface (UI) in a separate tab.
