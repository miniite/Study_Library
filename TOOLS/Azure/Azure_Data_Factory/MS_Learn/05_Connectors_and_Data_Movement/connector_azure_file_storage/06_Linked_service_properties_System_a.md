---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_file_storage/06_Linked_service_properties_System_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from or to Azure Files by using Azure Data Factory - Linked service properties - System-assigned managed identity authentication

[← Linked service properties - Shared access signature authentication](<05_Linked_service_properties_Shared_a.md>) · [Linked service properties - User-assigned managed identity authentication →](<07_Linked_service_properties_User_ass.md>) · section 6/18 of [Copy data from or to Azure Files by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/18)** - Learn how to copy data from Azure Files to supported sink data stores (or) from supported source data stores to Azure Files by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A data factory or Synapse pipeline can be associated with a [system-assigned managed identity for Azure resources](<../../12_Security/data_factory_service_identity/03_System_assigned_managed_identity.md#system-assigned-managed-identity>), which represents that resource for authentication to other Azure services. You can use this system-assigned managed identity for Azure Files authentication. To learn more about managed identities for Azure resources, see [Managed identities for Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/overview).

To use system-assigned managed identity authentication, follow these steps：

1. [Retrieve system-assigned managed identity information](<../../12_Security/data_factory_service_identity/_index.md>) by copying the value of the system-assigned managed identity object ID generated along with your factory or Synapse workspace.

2. Grant the managed identity permission in Azure Files. For more information on the roles, see this [article](https://learn.microsoft.com/en-us/azure/data-factory/../role-based-access-control/built-in-roles/storage#storage-file-data-smb-share-reader).

    - **As source**, in **Access control (IAM)**, grant at least the **Storage File Data Privileged Reader** role.
    - **As sink**, in **Access control (IAM)**, grant at least the **Storage File Data Privileged Contributor** role.

These properties are supported for an Azure Files linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The **type** property must be set to **AzureFileStorage**. | Yes |
| serviceEndpoint | Specify the Azure Files service endpoint with the pattern of `https://<accountName>.file.core.windows.net/`. | Yes |
| fileShare | Specify the file share. | Yes |
| snapshot | Specify the date of the [file share snapshot](https://learn.microsoft.com/en-us/azure/data-factory/../storage/files/storage-snapshots-files) if you want to copy from a snapshot. | No |
| connectVia | The [Integration Runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) to be used to connect to the data store. You can use Azure Integration Runtime. If not specified, it uses the default Azure Integration Runtime. |No |

>**Note**
>System-assigned managed identity authentication is only supported by Azure integration runtime.

**Example:**

```json
{
    "name": "AzureFileStorageLinkedService",
    "properties": {
        "type": "AzureFileStorage",
        "typeProperties": {            
            "serviceEndpoint": "https://<accountName>.file.core.windows.net/",
            "fileShare": "<file share name>",
            "snapshot": "<snapshot version>"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```
