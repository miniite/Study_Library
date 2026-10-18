---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_factory_ux_troubleshoot_guide/03_Change_linked_service_type_warning"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory Studio Issues - Change linked service type warning message in datasets

[← Connection failed error in Azure Data Factory Studio](<02_Connection_failed_error_in_Azure_D.md>) · [overview ↑](<_index.md>) · section 3/3 of [Troubleshoot Azure Data Factory Studio Issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to troubleshoot Azure Data Factory Studio issues.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-ux-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You might encounter the warning message below when you use a file format dataset in an activity, and later want to point to a linked service of a different type than what you used before in the activity (for example, from File System to Azure Data Lake Storage Gen2).

![Warning message](<../../_media/warning_message_b6706f.png>)

File format datasets can be used with all the file-based connectors, for example, you can configure a Parquet dataset on Azure Blob or Azure Data Lake Storage Gen2. Note each connector supports different set of data store related settings on the activity, and with different app model. 

On the ADF authoring UI, when you use a file format dataset in an activity - including Copy, Lookup, GetMetadata, Delete activities - and in a dataset you want to point to a linked service of different type from the current type in the activity (for example, switch from File System to ADLS Gen2), you would see this warning message. To make sure it’s a clean switch, upon your consent, the pipelines and activities that reference this dataset will be modified to use the new type as well, and any existing data store settings that are incompatible with the new type will be cleared since it no longer applies.

To learn more on which the supported data store settings for each connector, you can go to the corresponding connector article -> copy activity properties to see the detailed property list. Refer to [Amazon S3](<../../05_Connectors_and_Data_Movement/connector_amazon_simple_storage_service/_index.md>), [Azure Blob](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>), [Azure Data Lake Storage Gen1](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/_index.md>), [Azure Data Lake Storage Gen2](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>), [Azure Files](<../../05_Connectors_and_Data_Movement/connector_azure_file_storage/_index.md>), [File System](<../../05_Connectors_and_Data_Movement/connector_file_system/_index.md>), [FTP](<../../05_Connectors_and_Data_Movement/connector_ftp/_index.md>), [Google Cloud Storage](<../../05_Connectors_and_Data_Movement/connector_google_cloud_storage/_index.md>), [HDFS](<../../05_Connectors_and_Data_Movement/connector_hdfs/_index.md>), [HTTP](<../../05_Connectors_and_Data_Movement/connector_http/_index.md>), and [SFTP](<../../05_Connectors_and_Data_Movement/connector_sftp/_index.md>).

## Could not load resource while opening pipeline

When the user accesses a pipeline using Azure Data Factory Studio, an error message indicates, "Could not load resource 'xxxxxx'. Ensure no mistakes in the JSON and that referenced resources exist. Status: TypeError: Cannot read property 'xxxxx' of undefined, Possible reason: TypeError: Cannot read property 'xxxxxxx' of undefined."

The source of the error message is JSON file that describes the pipeline. It happens when customer uses Git integration and pipeline JSON files get corrupted for some reason. You'll see an error (red dot with x) left to pipeline name as shown.

![Pipeline JSON error](<../../_media/pipeline_json_error_7c7148.png>)

The solution is to fix JSON files at first and then reopen the pipeline using Authoring tool.

## Related content

For more troubleshooting help, try these resources:

* [Data Factory blog](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/bg-p/AzureDataFactoryBlog)
* [Data Factory feature requests](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
* [Stack Overflow forum for Data Factory](https://stackoverflow.com/questions/tagged/azure-data-factory)
* [X information about Data Factory](https://x.com/hashtag/DataFactory)
* [Microsoft Q&A question page](https://learn.microsoft.com/en-us/answers/topics/azure-data-factory.html)
