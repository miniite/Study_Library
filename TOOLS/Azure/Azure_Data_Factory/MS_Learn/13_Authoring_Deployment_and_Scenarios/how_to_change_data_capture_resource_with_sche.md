---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/how_to_change_data_capture_resource_with_sche"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource-with-schema-evolution"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Capture changed data with schema evolution from Azure SQL Database to a Delta sink by using a change data capture resource

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource-with-schema-evolution)

<!-- explainer:start -->
> **From Microsoft Learn** - Get step-by-step instructions on how to capture changed data with schema evolution from Azure SQL Database to a Delta sink by using a change data capture (CDC) resource.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource-with-schema-evolution](https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource-with-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

In this article, you use the Azure Data Factory user interface to create a change data capture (CDC) resource. The resource picks up changed data from an Azure SQL Database source and adds it to Delta Lake stored in Azure Data Lake Storage Gen2, in real time. This activity showcases the support of schema evolution by using a CDC resource between source and sink.

In this article, you learn how to:

* Create a CDC resource.
* Make dynamic schema changes to a source table.
* Validate schema changes at the target Delta sink.

You can modify and expand the configuration pattern in this article.

## Prerequisites

Before you begin the procedures in this article, make sure that you have these resources:

* **Azure subscription**. If you don't have an Azure subscription, create a [free Azure account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
* **SQL database**. You use Azure SQL Database as a source data store. If you don't have a SQL database, create one in the Azure portal.
* **Storage account**. You use Delta Lake stored in Azure Data Lake Storage Gen2 as a target data store. If you don't have a storage account, see [Create a storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create) for the steps to create one.

## Create a CDC artifact

1. Go to the **Author** pane in your data factory. Below **Pipelines**, a new top-level artifact called **Change Data Capture (preview)** appears.
  
   ![Screenshot of a new top-level artifact for change data capture on the Factory Resources pane.](<../_media/change_data_capture_resource_100_1f0d09.png>)
  
1. Hover over **Change Data Capture (preview)** until three dots appear. Then select **Change Data Capture (preview) Actions**.

   ![Screenshot of the button for change data capture actions appearing over the new top-level artifact.](<../_media/change_data_capture_resource_101_2b5447.png>)

1. Select **New CDC (preview)**. This step opens a flyout to begin the guided process.

   ![Screenshot of a list of change data capture actions.](<../_media/change_data_capture_resource_102_fdc57e.png>)
  
1. You're prompted to name your CDC resource. By default, the name is "adfcdc" with a number that increments by 1. You can replace this default name with a name that you choose.

   ![Screenshot of the text box to update the name of a resource.](<../_media/change_data_capture_resource_103_8b7dca.png>)
  
1. Use the dropdown list to choose your data source. For this article, select **Azure SQL Database**.

   ![Screenshot of the guided process flyout with source options in a dropdown list.](<../_media/change_data_capture_resource_104_c1e5bc.png>)

1. You're prompted to select a linked service. Create a new linked service or select an existing one.

   ![Screenshot of the box to choose or create a linked service.](<../_media/change_data_capture_resource_105_d20a01.png>)

1. After you select a linked service, you're prompted to select source tables. Use the checkboxes to select the source tables, and then select the **Incremental column** value by using the dropdown list.

   ![Screenshot that shows selection of a source table and an incremental column.](<../_media/change_data_capture_resource_106_455a2a.png>)

   The pane lists only tables that have supported incremental column data types.

   > **Note**
   > To enable CDC with schema evolution in an Azure SQL Database source, choose tables based on watermark columns rather than tables that are native SQL CDC enabled.

1. After you select the source tables, select **Continue** to set your data target.

   ![Screenshot of the Continue button in the guided process to select a data target.](<../_media/change_data_capture_resource_107_16cb07.png>)

1. Select a **Target type** value by using the dropdown list. For this article, select **Delta**.

   ![Screenshot of a dropdown menu of all data target types.](<../_media/change_data_capture_resource_108_68758f.png>)

1. You're prompted to select a linked service. Create a new linked service or select an existing one.

   ![Screenshot of the box to choose or create a linked service to your data target.](<../_media/change_data_capture_resource_109_71551e.png>)

1. Select your target data folder. You can use either:

   * The **Browse** button under **Target base path**, which helps you automatically populate the browse path for all the new tables selected for a source.
   * The **Browse** button outside to individually select the folder path.

   ![Screenshot of a folder icon to browse for a folder path.](<../_media/change_data_capture_resource_110_245793.png>)

1. After you select a folder path, select the **Continue** button.

   ![Screenshot of the Continue button in the guided process to proceed to the next step.](<../_media/change_data_capture_resource_111_395aaf.png>)

1. A new tab for capturing change data appears. This tab is the CDC studio, where you can configure your new resource.

   ![Screenshot of the change data capture studio.](<../_media/change_data_capture_resource_112_7aafd8.png>)
  
   A new mapping is automatically created for you. You can update the **Source Table** and **Target Table** selections for your mapping by using the dropdown lists.

   ![Screenshot of the source-to-target mapping in the change data capture studio.](<../_media/change_data_capture_resource_113_5dbc19.png>)

1. After you select your tables, their columns are mapped by default with the **Auto map** toggle turned on. **Auto map** automatically maps the columns by name in the sink, picks up new column changes when the source schema evolves, and flows this information to the supported sink types.

   ![Screenshot of the toggle for automatic mapping turned on.](<../_media/change_data_capture_resource_114_62d33e.png>)

   > **Note**
   > Schema evolution works only when the **Auto map** toggle is turned on. To learn how to edit column mappings or include transformations, see [Capture changed data with a change data capture resource](<how_to_change_data_capture_resource/_index.md>).

1. Select the **Keys** link, and then select the **Keys** column to be used for tracking the delete operations.

   ![Screenshot of the link to enable Keys column selection.](<../_media/change_data_capture_resource_115_fb4082.png>)

   ![Screenshot of selecting a Keys column for the selected source.](<../_media/change_data_capture_resource_116_b0b0f8.png>)

1. After your mappings are complete, set your CDC latency by using the **Set Latency** button.

   ![Screenshot of the Set Latency button at the top of the canvas.](<../_media/change_data_capture_resource_117_1c3b5a.png>)

1. Select the latency of your CDC, and then select **Apply** to make the changes.

   By default, latency is set to **15 minute**. The example in this article uses the **Real-time** option for latency. Real-time latency continuously picks up changes in your source data in intervals of less than 1 minute.

   For other latencies (for example, if you select 15 minutes), your change data capture will process your source data and pick up any changed data since the last processed time.

   ![Screenshot of the options for setting latency.](<../_media/change_data_capture_resource_118_53b503.png>)

1. After you finish configuring your CDC, select **Publish all** to publish your changes.

   ![Screenshot of the publish button at the top of the canvas.](<../_media/change_data_capture_resource_119_adf893.png>)

   > **Note**
   > If you don't publish your changes, you won't be able to start your CDC resource. The **Start** button in the next step will be unavailable.

1. Select **Start** to start running your change data capture.

   ![Screenshot of the Start button at the top of the canvas.](<../_media/change_data_capture_resource_120_eb2859.png>)

Now that your change data capture is running, you can:

* Use the monitoring page to see how many changes (insert, update, or delete) were read and written, along with other diagnostic information.

  ![Screenshot of the monitoring page of a selected change data capture.](<../_media/change_data_capture_resource_121_54cd3d.png>)

  ![Screenshot of the monitoring page of a selected change data capture with a detailed view.](<../_media/change_data_capture_resource_122_a415c3.png>)

* Validate that the change data arrived in Delta Lake stored in Azure Data Lake Storage Gen2, in Delta format.

  ![Screenshot of a target Delta folder.](<../_media/change_data_capture_resource_123_a07e39.png>)
  
* Validate the schema of the change data that arrived.

  ![Screenshot of a Delta file.](<../_media/change_data_capture_resource_124_3c757d.png>)

## Make dynamic schema-level changes to the source tables

1. Add a new **PersonalEmail** column to the source table by using an `ALTER TABLE` T-SQL statement, as shown in the following example.

   ![Screenshot of the ALTER command in Azure Data Studio.](<../_media/change_data_capture_resource_125_923424.png>)

1. Validate that the new **PersonalEmail** column appears in the existing table.

   ![Screenshot of a new table design with a column added for personal email.](<../_media/change_data_capture_resource_126_bf34c1.png>)
  
## Validate schema changes at the Delta sink

Confirm that the new column **PersonalEmail** appears in the Delta sink. You now know that change data with schema changes arrived at the target.

![Screenshot of a Delta file with a schema change.](<../_media/change_data_capture_resource_128_cb6c75.png>)

## Related content

* [Learn more about the CDC resource](<../09_Change_Data_Capture/concepts_change_data_capture_resource.md>)
