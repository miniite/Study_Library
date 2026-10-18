---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/delete_activity/03_Type_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/delete-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delete Activity in Azure Data Factory and Azure Synapse Analytics - Type properties

[← Create a Delete activity with UI](<02_Create_a_Delete_activity_with_UI.md>) · [Monitoring →](<04_Monitoring.md>) · section 3/9 of [Delete Activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to delete files in various file stores with the Delete Activity in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/delete-activity](https://learn.microsoft.com/en-us/azure/data-factory/delete-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Property | Description | Required |
| --- | --- | --- |
| dataset | Provides the dataset reference to determine which files or folder to be deleted | Yes |
| recursive | Indicates whether the files are deleted recursively from the subfolders or only from the specified folder.  | No. The default is `false`. |
| maxConcurrentConnections | The number of the connections to connect to storage store concurrently for deleting folder or files.   |  No. The default is `1`. |
| enable logging | Indicates whether you need to record the deleted folder or file names. If true, you need to further provide a storage account to save the log file, so that you can track the behaviors of the Delete activity by reading the log file. | No |
| logStorageSettings | Only applicable when enablelogging = true.<br/><br/>A group of storage properties that can be specified where you want to save the log file containing the folder or file names deleted by the Delete activity. | No |
| linkedServiceName | Only applicable when enablelogging = true.<br/><br/>The linked service of [Azure Storage](<../connector_azure_blob_storage/03_Linked_service_properties.md#linked-service-properties>), [Azure Data Lake Storage Gen1](<../connector_azure_data_lake_store/03_Linked_service_properties.md#linked-service-properties>), or [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/03_Linked_service_properties.md#linked-service-properties>) to store the log file that contains the folder or file names deleted by the Delete activity. Be aware it must be configured with the same type of Integration Runtime from the one used by delete activity to delete files. | No |
| path | Only applicable when enablelogging = true.<br/><br/>The path to save the log file in your storage account. If you don't provide a path, the service creates a container for you. | No |
