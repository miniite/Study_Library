---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_sap_bw_data/03_Incremental_copy_from_SAP_BW_Open"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics - Incremental copy from SAP BW Open Hub

[← Do a full copy from SAP BW Open Hub](<02_Do_a_full_copy_from_SAP_BW_Open_Hu.md>) · [SAP BW Open Hub Destination configurations →](<04_SAP_BW_Open_Hub_Destination_config.md>) · section 3/4 of [Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Copy data from SAP Business Warehouse (BW) with Azure Data Factory or Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data](https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Tip**
> See [SAP BW Open Hub connector delta extraction flow](<../../05_Connectors_and_Data_Movement/connector_sap_business_warehouse_open_hub/03_Delta_extraction_flow.md#delta-extraction-flow>) to learn how the SAP BW Open Hub connector copies incremental data from SAP BW. This article can also help you understand basic connector configuration.

Now, let's continue to configure incremental copy from SAP BW Open Hub.

Incremental copy uses a "high-watermark" mechanism that's based on the **request ID**. That ID is automatically generated in SAP BW Open Hub Destination by the DTP. The following diagram shows this workflow:

![Incremental copy workflow flow chart](<../../_media/incremental_copy_workflow_39695f.png>)

On the home page, select **Pipeline templates** in the **Discover more** section to use the built-in template.

1. Search for **SAP BW** to find and select the **Incremental copy from SAP BW to Azure Data Lake Storage Gen2** template. This template copies data into Azure Data Lake Storage Gen2. You can use a similar workflow to copy to other sink types.

2. On the template's main page, select or create the following three connections, and then select **Use this template** in the lower-right corner of the window.

   - **Azure Blob storage**: In this walkthrough, we use Azure Blob storage to store the high watermark, which is the *max copied request ID*.
   - **SAP BW Open Hub**: This is the source to copy data from. Refer to the previous full-copy walkthrough for detailed configuration.
   - **Azure Data Lake Storage Gen2**: This is the sink to copy data to. Refer to the previous full-copy walkthrough for detailed configuration.

   ![Incremental copy from SAP BW template](<../../_media/incremental_copy_from_sap_bw_template_f4ab25.png>)

3. This template generates a pipeline with the following three activities and makes them chained on-success: *Lookup*, *Copy Data*, and *Web*.

   Go to the pipeline **Parameters** tab. You see all the configurations that you need to provide.

   ![Incremental copy from SAP BW configuration](<../../_media/incremental_copy_from_sap_bw_pipeline_co_e217ac.png>)

   - **SAPOpenHubDestinationName**: Specify the Open Hub table name to copy data from.

   - **Data_Destination_Container**: Specify the destination Azure Data Lake Storage Gen2 container to copy data to. If the container doesn't exist, the copy activity creates one during execution.
  
   - **Data_Destination_Directory**: Specify the folder path under the Azure Data Lake Storage Gen2 container to copy data to. If the path doesn't exist, the copy activity creates a path during execution.
  
   - **HighWatermarkBlobContainer**: Specify the container to store the high-watermark value.

   - **HighWatermarkBlobDirectory**: Specify the folder path under the container to store the high-watermark value.

   - **HighWatermarkBlobName**: Specify the blob name to store the high watermark value, such as `requestIdCache.txt`. In Blob storage, go to the corresponding path of HighWatermarkBlobContainer+HighWatermarkBlobDirectory+HighWatermarkBlobName, such as *container/path/requestIdCache.txt*. Create a blob with content 0.

      ![Blob content](<../../_media/blob_f64342.png>)

   - **LogicAppURL**: In this template, we use WebActivity to call Azure Logic Apps to set the high-watermark value in Blob storage. Or, you can use Azure SQL Database to store it. Use a stored procedure activity to update the value.

      You must first create a logic app, as the following image shows. Then, paste in the **HTTP POST URL**.

      ![Logic App configuration](<../../_media/logic_app_config_f3c453.png>)

      1. Go to the Azure portal. Select a new **Logic Apps** service. Select **+Blank Logic App** to go to **Logic Apps Designer**.

      2. Create a trigger of **When an HTTP request is received**. Specify the HTTP request body as follows:

         ```json
         {
            "properties": {
               "sapOpenHubMaxRequestId": {
                  "type": "string"
               }
            },
            "type": "object"
         }
         ```

      3. Add a **Create blob** action. For **Folder path** and **Blob name**, use the same values that you configured previously in *HighWatermarkBlobContainer+HighWatermarkBlobDirectory* and *HighWatermarkBlobName*.

      4. Select **Save**. Then, copy the value of **HTTP POST URL** to use in the pipeline.

4. After you provide the pipeline parameters, select **Debug** > **Finish** to invoke a run to validate the configuration. Or, select **Publish** to publish all the changes, and then select **Add trigger** to execute a run.
