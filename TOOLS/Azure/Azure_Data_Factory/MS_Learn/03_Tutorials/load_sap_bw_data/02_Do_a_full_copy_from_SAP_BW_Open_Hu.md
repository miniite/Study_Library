---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_sap_bw_data/02_Do_a_full_copy_from_SAP_BW_Open_Hu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics - Do a full copy from SAP BW Open Hub

[← Prerequisites](<01_Prerequisites.md>) · [Incremental copy from SAP BW Open Hub →](<03_Incremental_copy_from_SAP_BW_Open.md>) · section 2/4 of [Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Copy data from SAP Business Warehouse (BW) with Azure Data Factory or Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data](https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the Azure portal, go to your service. Select **Open** on the **Open Azure Data Factory Studio** or **Open Synapse Studio** tile to open the service UI in a separate tab.

1. On the home page, select **Ingest** to open the Copy Data tool.

2. On the **Properties** page, choose **Built-in copy task** under **Task type**, and choose **Run once now** under **Task cadence or task schedule**, and then select **Next**.

3. On the **Source data store** page, select **+ New connection**. Select **SAP BW Open Hub** from the connector gallery, and then select **Continue**. To filter the connectors, you can type **SAP** in the search box.

4. On the **New connection (SAP BW Open Hub)** page, follow these steps to create a new connection.

   1. From the **Connect via integration runtime** list, select an existing self-hosted IR. Or, choose to create one if you don't have one yet.

      To create a new self-hosted IR, select **+New**, and then select **Self-hosted**. Enter a **Name**, and then select **Next**. Select **Express setup** to install on the current computer, or follow the **Manual setup** steps that are provided.

      As mentioned in [Prerequisites](#prerequisites), make sure that you have SAP Connector for Microsoft .NET 3.0  installed on the same computer where the self-hosted IR is running.

   2. Fill in the SAP BW **Server name**, **System number**, **Client ID**, **Language** (if other than **EN**), **User name**, and **Password**.

   3. Select **Test connection** to validate the settings, and then select **Create**.

   ![Create SAP BW Open Hub-linked service page](<../../_media/create_sap_bw_open_hub_linked_service_8754fd.png>)

   4. On the **Source data store** page, select the newly created connection in the **Connection** block.

   5. In the section of selecting Open Hub destinations, browse the Open Hub Destinations that are available in your SAP BW. You can preview the data in each destination by selecting the preview button at the end of each row. Select the OHD to copy data from, and then select **Next**.
   
   ![Screenshot showing the 'Source data store' page.](<../../_media/source_data_store_page_3860f7.png>)

5. Specify a filter, if you need one. If your OHD only contains data from a single data-transfer process (DTP) execution with a single request ID, or you're sure that your DTP is finished and you want to copy the data, clear the **Exclude Last Request** check box in **Advanced** section. You can preview the data by selecting **Preview data** button.

   Learn more about these settings in the [SAP BW Open Hub Destination configurations](#sap-bw-open-hub-destination-configurations) section of this article. Then select **Next**.

   ![Configure SAP BW Open Hub filter](<../../_media/configure_sap_bw_open_hub_filter_0b22ec.png>)

6. On the **Destination data store** page, select **+ New connection** > **Azure Data Lake Storage Gen2** > **Continue**.

7. On the **New connection (Azure Data Lake Storage Gen2)** page, follow these steps to create a connection.
   1. Select your Data Lake Storage Gen2-capable account from the **Name** drop-down list.
   2. Select **Create** to create the connection.

   ![Create an ADLS Gen2 linked service page](<../../_media/create_adls_gen2_linked_service_7138ad.png>)

8. On the **Destination data store** page, select the newly created connection in the **Connection** section, and enter **copyfromopenhub** as the output folder name. Then select **Next**.

   ![Screenshot showing the 'Destination data store' page.](<../../_media/destination_data_store_page_9cdde9.png>)

9. On the **File format setting** page, select **Next** to use the default settings.

    ![Specify sink format page](<../../_media/specify_sink_format_c49ae2.png>)

10. On the **Settings** page, specify a **Task name**, and expand **Advanced**. Enter a value for **Degree of copy parallelism** such as 5 to load from SAP BW in parallel. Then select **Next**.

    ![Configure copy settings](<../../_media/configure_copy_settings_bce40d.png>)

11. On the **Summary** page, review the settings. Then select **Next**.

    ![Screenshot showing the Summary page.](<../../_media/summary_page_09db18.png>)

12. On the **Deployment** page, select **Monitor** to monitor the pipeline.

13. Notice that the **Monitor** tab on the left side of the page is automatically selected. You can use links under the **Pipeline name** column in the **Pipeline runs** page to view activity details and to rerun the pipeline.

14. To view activity runs that are associated with the pipeline run, select links under the **Pipeline name** column. There's only one activity (copy activity) in the pipeline, so you see only one entry. To switch back to the pipeline-runs view, select the **All pipeline runs** link at the top. Select **Refresh** to refresh the list.

    ![Activity-monitoring screen](<../../_media/activity_monitoring_4f8c32.png>)

15. To monitor the execution details for each copy activity, select the **Details** link, which is an eyeglasses icon in the same row of each copy activity in the activity-monitoring view. Available details include the data volume copied from the source to the sink, data throughput, execution steps and duration, and configurations used.

    ![Activity monitoring details](<../../_media/activity_monitoring_details_805c9e.png>)

16. To view the **maximum Request ID** of each copy activity, go back to the activity-monitoring view and select **Output** in the same row of each copy activity.

    ![Activity output screen](<../../_media/activity_output_f24ef6.png>)

    ![Activity output details view](<../../_media/activity_output_details_be0840.png>)
