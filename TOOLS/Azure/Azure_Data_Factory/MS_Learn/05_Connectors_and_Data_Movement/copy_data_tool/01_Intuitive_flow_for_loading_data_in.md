---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_data_tool/01_Intuitive_flow_for_loading_data_in"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy Data tool in Azure Data Factory and Synapse Analytics - Intuitive flow for loading data into a data lake

[← overview](<_index.md>) · [Schema capture and automatic mapping →](<02_Schema_capture_and_automatic_mappi.md>) · section 1/3 of [Copy Data tool in Azure Data Factory and Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about the Copy Data tool in the Azure Data Factory and Synapse Analytics UI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool](https://learn.microsoft.com/en-us/azure/data-factory/copy-data-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tool allows you to easily move data from a wide variety of sources to destinations in minutes with an intuitive flow:  

1. Configure settings for the **source**.
2. Configure settings for the **destination**. 
3. Configure **advanced settings** for the copy operation such as column mapping, performance settings, and fault tolerance settings. 
4. Specify a **schedule** for the data loading task. 
5. Review **summary** of entities to be created. 
6. **Edit** the pipeline to update settings for the copy activity as needed. 

   The tool is designed with big data in mind from the start, with support for diverse data and object types. You can use it to move hundreds of folders, files, or tables. The tool supports automatic data preview, schema capture and automatic mapping, and data filtering as well.

![Copy Data tool](<../../_media/copy_data_tool_6df068.png>)

## Automatic data preview

You can preview part of the data from the selected source data store, which allows you to validate the data that is being copied. In addition, if the source data is in a text file, the Copy Data tool parses the text file to automatically detect the row and column delimiters, and schema.

![File settings](<../../_media/file_format_settings_4a5a5d.png>)

After the detection, select **Preview data**:

![Detected file settings and preview](<../../_media/after_detection_5249a6.png>)
