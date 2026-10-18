---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_file_system/04_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-file-system"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from a file system by using Azure Data Factory or Azure Synapse Analytics - Linked service properties

[← Create a file system linked service using UI](<03_Create_a_file_system_linked_servic.md>) · [Dataset properties →](<05_Dataset_properties.md>) · section 4/14 of [Copy data to or from a file system by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/14)** - Learn how to copy data from file system to supported sink data stores, or from supported source data stores to file system, using an Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-file-system](https://learn.microsoft.com/en-us/azure/data-factory/connector-file-system); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following properties are supported for file system linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property must be set to: **FileServer**. | Yes |
| host | Specifies the root path of the folder that you want to copy. Use the escape character "\" for special characters in the string. See [Sample linked service and dataset definitions](#sample-linked-service-and-dataset-definitions) for examples. | Yes |
| userId | Specify the ID of the user who has access to the server. | Yes |
| password | Specify the password for the user (userId). Mark this field as a SecureString to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). | Yes |
| connectVia | The [Integration Runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) to be used to connect to the data store. Learn more from [Prerequisites](#prerequisites) section. If not specified, it uses the default Azure Integration Runtime. |No |

### Sample linked service and dataset definitions

| Scenario | "host" in linked service definition | "folderPath" in dataset definition |
|:--- |:--- |:--- |
| Remote shared folder: <br/><br/>Examples: \\\\myserver\\share\\\* or \\\\myserver\\share\\folder\\subfolder\\* |In JSON: `\\\\myserver\\share`<br/>On UI: `\\myserver\share` |In JSON: `.\\` or `folder\\subfolder`<br/>On UI: `.\` or `folder\subfolder` |

>**Note**
>When authoring via UI, you don't need to input double backslash (`\\`) to escape like you do via JSON, specify single backslash.

>**Note**
>Copying files from local machine is not supported under Azure Integration Runtime.<br>
>Refer to the command line from [here](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/04_Set_up_a_self_hosted_integration_r.md#set-up-an-existing-self-hosted-ir-via-local-powershell>) to enable the access to the local machine under Self-hosted integration runtime. By default, it's disabled.

**Example:**

```json
{
    "name": "FileLinkedService",
    "properties": {
        "type": "FileServer",
        "typeProperties": {
            "host": "<host>",
            "userId": "<domain>\\<user>",
            "password": {
                "type": "SecureString",
                "value": "<password>"
            }
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```
