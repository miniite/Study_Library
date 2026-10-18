---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sap_business_warehouse_open_hub/06_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from SAP Business Warehouse via Open Hub using Azure Data Factory or Synapse Analytics - Linked service properties

[← Getting started](<05_Getting_started.md>) · [Dataset properties →](<07_Dataset_properties.md>) · section 6/8 of [Copy data from SAP Business Warehouse via Open Hub using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to copy data from SAP Business Warehouse (BW) via Open Hub to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub](https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following properties are supported for SAP Business Warehouse Open Hub linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property must be set to: **SapOpenHub** | Yes |
| server | Name of the server on which the SAP BW instance resides. | Yes |
| systemNumber | System number of the SAP BW system.<br/>Allowed value: two-digit decimal number represented as a string. | Yes |
| messageServer | The host name of the SAP message server.<br/>Use to connect to an SAP message server. | No |
| messageServerService | The service name or port number of the message server.<br/>Use to connect to an SAP message server. | No |
| systemId | The ID of the SAP system where the table is located.<br/>Use to connect to an SAP message server. | No |
| logonGroup | The logon group for the SAP system.<br/>Use to connect to an SAP message server. | No |
| clientId | Client ID of the client in the SAP W system.<br/>Allowed value: three-digit decimal number represented as a string. | Yes |
| language | Language that the SAP system uses. | No (default value is **EN**)|
| userName | Name of the user who has access to the SAP server. | Yes |
| password | Password for the user. Mark this field as a SecureString to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). | Yes |
| connectVia | The [Integration Runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) to be used to connect to the data store. A Self-hosted Integration Runtime is required as mentioned in [Prerequisites](#prerequisites). |Yes |

**Example:**

```json
{
    "name": "SapBwOpenHubLinkedService",
    "properties": {
        "type": "SapOpenHub",
        "typeProperties": {
            "server": "<server name>",
            "systemNumber": "<system number>",
            "clientId": "<client id>",
            "userName": "<SAP user>",
            "password": {
                "type": "SecureString",
                "value": "<Password for SAP user>"
            }
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```
