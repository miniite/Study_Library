---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/how_to_change_data_capture_resource/01_Prerequisites_Create_a_CDC_artifac"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Capture changed data from Azure Data Lake Storage Gen2 to Azure SQL Database by using a change data capture resource - Prerequisites + Create a CDC artifact

[← overview](<_index.md>) · [Monitor your change data capture →](<02_Monitor_your_change_data_capture.md>) · section 1/2 of [Capture changed data from Azure Data Lake Storage Gen2 to Azure SQL Database by using a change data capture resource](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Get step-by-step instructions on how to capture changed data from Azure Data Lake Storage Gen2 to Azure SQL Database by using a change data capture (CDC) resource.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource](https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Before you begin the procedures in this article, make sure that you have these resources:

* **Azure subscription**. If you don't have an Azure subscription, create a [free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
* **SQL database**. You use Azure SQL Database as a source data store. If you don't have a SQL database, create one in the Azure portal.
* **Storage account**. You use Delta Lake stored in Azure Data Lake Storage Gen2 as a target data store. If you don't have a storage account, see [Create a storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create) for the steps to create one.

1. Go to the **Author** pane in your data factory. Below **Pipelines**, a new top-level artifact called **Change Data Capture (preview)** appears.
  
   ![Screenshot of a new top-level artifact for change data capture on the Factory Resources pane.](<../../_media/change_data_capture_resource_61_2a55d8.png>)
  
1. Hover over **Change Data Capture (preview)** until three dots appear. Then select **Change Data Capture (preview) Actions**.

   ![Screenshot of the button for change data capture actions appearing over the new top-level artifact.](<../../_media/change_data_capture_resource_62_eb5aec.png>)

1. Select **New CDC (preview)**. This step opens a flyout to begin the guided process.

   ![Screenshot of a list of change data capture actions.](<../../_media/change_data_capture_resource_63_ffb8a1.png>)
  
1. You're prompted to name your CDC resource. By default, the name is "adfcdc" with a number that increments by 1. You can replace this default name with a name that you choose.

   ![Screenshot of the text box to update the name of a resource.](<../../_media/change_data_capture_resource_64_7b26ba.png>)

1. Use the dropdown list to choose your data source. For this article, select **DelimitedText**.

   ![Screenshot of the guided process flyout with source options in a dropdown list.](<../../_media/change_data_capture_resource_65_bfa66b.png>)

1. You're prompted to select a linked service. Create a new linked service or select an existing one.

   ![Screenshot of the box to choose or create a linked service.](<../../_media/change_data_capture_resource_93_698654.png>)
  
1. Use the **Source settings** area to optionally set advanced source configurations, including column and row delimiters.

   ![Screenshot of advanced source settings to set delimiters.](<../../_media/change_data_capture_resource_94_3f9b8c.png>)

   If you don't manually edit these source settings, they're set to the defaults.

1. Use the **Browse** button to select your source data folder.

   ![Screenshot of a folder icon to browse for a folder path.](<../../_media/change_data_capture_resource_95_c20c54.png>)

1. After you select a folder path, select **Continue** to set your data target.

   ![Screenshot of the Continue button in the guided process to select data targets.](<../../_media/change_data_capture_resource_96_162645.png>)

   You can choose to add multiple source folders by using the plus (**+**) button. The other sources must also use the same linked service that you already selected.

1. Select a **Target type** value by using the dropdown list. For this article, select **Azure SQL Database**.

   ![Screenshot of a dropdown menu of all data target types.](<../../_media/change_data_capture_resource_69_8c2840.png>)

1. You're prompted to select a linked service. Create a new linked service or select an existing one.

   ![Screenshot of the box to choose or create a linked service to your data target.](<../../_media/change_data_capture_resource_70_499559.png>)

1. For **Target tables**, you can create a new target table or select an existing one:

   * To create a target table, select the **New entities** tab, and then select **Edit new tables**.

     ![Screenshot of the tab to create new tables for your target.](<../../_media/change_data_capture_resource_72_dc30e0.png>)

   * To select an existing table, select the **Existing entities** tab, and then use the checkbox to choose a table. Use the **Preview** button to view your table data.

     ![Screenshot of the tab to choose tables for your target.](<../../_media/change_data_capture_resource_71_b3cd57.png>)

   If existing tables at the target have matching names, they're selected by default under **Existing entities**. If not, new tables with matching names are created under **New entities**. Additionally, you can edit new tables by using the **Edit new tables** button.

1. You can use the checkboxes to choose multiple target tables from your SQL database. After you finish choosing target tables, select **Continue**.

   ![Screenshot of the Continue button in the guided process to proceed to the next step.](<../../_media/change_data_capture_resource_73_193920.png>)

1. A new tab for capturing change data appears. This tab is the CDC studio, where you can configure your new resource.

   ![Screenshot of the change data capture studio.](<../../_media/change_data_capture_resource_74_351136.png>)

   A new mapping is automatically created for you. You can update the **Source Table** and **Target Table** selections for your mapping by using the dropdown lists.

   ![Screenshot of the source-to-target mapping in the change data capture studio.](<../../_media/change_data_capture_resource_75_a070f7.png>)

1. After you select your tables, their columns are mapped by default with the **Auto map** toggle turned on. **Auto map** automatically maps the columns by name in the sink, picks up new column changes when the source schema evolves, and flows this information to the supported sink types.

   If you want to use **Auto map** and not change any column mappings, go directly to step 18.

   ![Screenshot of the toggle for automatic mapping turned on.](<../../_media/change_data_capture_resource_76_997bc6.png>)

   If you want to enable the column mappings, select the mappings and turn off the **Auto map** toggle. Then, select the **Column mappings** button to view the mappings.

   ![Screenshot of mapping selection, the toggle for automatic mapping turned off, and the button for column mappings.](<../../_media/change_data_capture_resource_77_324aaa.png>)
  
   You can switch back to automatic mapping anytime by turning on the **Auto map** toggle.
  
1. View your column mappings. Use the dropdown lists to edit your column mappings for **Mapping method**, **Source column**, and **Target column**.

   ![Screenshot of the page for editing column mappings.](<../../_media/change_data_capture_resource_78_b65125.png>)

   From this page, you can:

   * Add more column mappings by using the **New mapping** button. Use the dropdown lists to make selections for **Mapping method**, **Source column**, and **Target column**.
   * Select the **Keys** column if you want to track the delete operation for supported sink types.
   * Select the **Refresh** button under **Data preview** to visualize how the data looks at the target.
  
   ![Screenshot of the button for adding column mappings, the dropdown list for mapping methods, the Keys column, and the Refresh button.](<../../_media/change_data_capture_resource_79_2ff6d6.png>)

1. When your mapping is complete, select the arrow button to return to the main CDC canvas.

   ![Screenshot of the button to go back to the table mapping page.](<../../_media/change_data_capture_resource_80_acae1c.png>)

1. You can add more source-to-target mappings in one CDC artifact. Use the **Edit** button to add more data sources and targets. Then, select **New mapping** and use the drop-down lists to set a new source and target. You can turn **Auto map** on or off for each of these mappings independently.

   ![Screenshot of the button to add new sources and the button to set a new source-to-target mapping.](<../../_media/change_data_capture_resource_81_006277.png>)

1. After your mappings are complete, set your CDC latency by using the **Set Latency** button.

   ![Screenshot of the Set Latency button at the top of the canvas.](<../../_media/change_data_capture_resource_82_9f3fd2.png>)
  
1. Select the latency of your CDC, and then select **Apply** to make the changes.

   By default, latency is set to **15 minute**. The example in this article uses the **Real-time** option for latency. Real-time latency continuously picks up changes in your source data in intervals of less than 1 minute.

   For other latencies (for example, if you select 15 minutes), your change data capture will process your source data and pick up any changed data since the last processed time.

   ![Screenshot of the options for setting latency.](<../../_media/change_data_capture_resource_83_1d5b60.png>)

   > **Note**
   > If support is extended to streaming data integration (Azure Event Hubs and Kafka data sources), the latency will be set to **Real-time** by default.

1. After you finish configuring your CDC, select **Publish all** to publish your changes.

   ![Screenshot of the publish button at the top of the canvas.](<../../_media/change_data_capture_resource_84_6b42ba.png>)

   > **Note**
   > If you don't publish your changes, you won't be able to start your CDC resource. The **Start** button in the next step will be unavailable.

1. Select **Start** to start running your change data capture.

   ![Screenshot of the Start button at the top of the canvas.](<../../_media/change_data_capture_resource_85_724c91.png>)
