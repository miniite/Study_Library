---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/how_to_change_data_capture_resource/02_Monitor_your_change_data_capture"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Capture changed data from Azure Data Lake Storage Gen2 to Azure SQL Database by using a change data capture resource - Monitor your change data capture

[← Prerequisites + Create a CDC artifact](<01_Prerequisites_Create_a_CDC_artifac.md>) · [overview ↑](<_index.md>) · section 2/2 of [Capture changed data from Azure Data Lake Storage Gen2 to Azure SQL Database by using a change data capture resource](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Get step-by-step instructions on how to capture changed data from Azure Data Lake Storage Gen2 to Azure SQL Database by using a change data capture (CDC) resource.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource](https://learn.microsoft.com/en-us/azure/data-factory/how-to-change-data-capture-resource); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Open the **Monitor** pane by using either of these methods:

   * Select **Monitor** in the Azure portal.

     ![Screenshot of the Monitor button in the Azure portal.](<../../_media/change_data_capture_resource_86_175bfe.png>)

   * Select the monitoring icon from the CDC designer.

     ![Screenshot of the monitoring icon at the top of the CDC canvas.](<../../_media/change_data_capture_resource_87_546d5c.png>)

1. Select **Change Data Capture (preview)** to view your CDC resources.

   ![Screenshot of the Change Data Capture button.](<../../_media/change_data_capture_resource_88_c50b13.png>)

   The **Change Data Capture** pane shows the **Source**, **Target**, **Status**, and **Last processed** information for your change data capture.

   ![Screenshot of an overview of the change data capture monitoring page.](<../../_media/change_data_capture_resource_89_9b2bdb.png>)

1. Select the name of your CDC to see more details. You can see how many changes (insert, update, or delete) were read and written, along with other diagnostic information.

   ![Screenshot of the detailed monitoring of a selected change data capture.](<../../_media/change_data_capture_resource_90_40ba60.png>)

   If you set up multiple mappings in your change data capture, each mapping appears as a different color. Select the bar to see specific details for each mapping, or use the diagnostics information at the bottom of the pane.

   ![Screenshot of the detailed monitoring information for a change data capture with multiple source-to-target mappings.](<../../_media/change_data_capture_resource_91_f217bf.png>)
  
   ![Screenshot of a detailed breakdown of each mapping in a change data capture artifact.](<../../_media/change_data_capture_resource_92_255e5c.png>)

## Related content

* [Learn more about the CDC resource](<../../09_Change_Data_Capture/concepts_change_data_capture_resource.md>)
