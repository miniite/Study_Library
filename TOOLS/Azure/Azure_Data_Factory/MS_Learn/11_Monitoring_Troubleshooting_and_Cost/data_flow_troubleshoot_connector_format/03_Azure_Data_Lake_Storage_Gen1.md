---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/data_flow_troubleshoot_connector_format/03_Azure_Data_Lake_Storage_Gen1"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot connector and format issues in mapping data flows in Azure Data Factory - Azure Data Lake Storage Gen1

[← Azure Cosmos DB and JSON format](<02_Azure_Cosmos_DB_and_JSON_format.md>) · [Azure Data Lake Storage Gen2 →](<04_Azure_Data_Lake_Storage_Gen2.md>) · section 3/11 of [Troubleshoot connector and format issues in mapping data flows in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn how to troubleshoot data flow problems related to connector and format in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-troubleshoot-connector-format); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Fail to create files with service principle authentication

#### Symptoms
When you try to move or transfer data from different sources into the ADLS gen1 sink, if the linked service's authentication method is service principle authentication, your job might fail with the following error message:

`org.apache.hadoop.security.AccessControlException: CREATE failed with error 0x83090aa2 (Forbidden. ACL verification failed. Either the resource does not exist or the user is not authorized to perform the requested operation.). [2b5e5d92-xxxx-xxxx-xxxx-db4ce6fa0487] failed with error 0x83090aa2 (Forbidden. ACL verification failed. Either the resource does not exist or the user is not authorized to perform the requested operation.)`

#### Cause

The RWX permission or the dataset property isn't set correctly.

#### Recommendation

- If the target folder doesn't have correct permissions, refer to this document to assign the correct permission in Gen1: [Use service principal authentication](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/03_Linked_service_properties.md#use-service-principal-authentication>).

- If the target folder has the correct permission and you use the file name property in the data flow to target to the right folder and file name, but the file path property of the dataset isn't set to the target file path (usually leave not set), as the example shown in the following pictures, you encounter this failure because the backend system tries to create files based on the file path of the dataset, and the file path of the dataset doesn't have the correct permission.
    
    ![Screenshot that shows the file path property.](<../../_media/file_path_property_e7ee25.png>) 
    
    ![Screenshot that shows the file name property.](<../../_media/file_name_property_1d5222.png>) 

    
    There are two methods to solve this issue:
    1. Assign the WX permission to the file path of the dataset.
    1. Set the file path of the dataset as the folder with WX permission, and set the rest folder path and file name in data flows.
