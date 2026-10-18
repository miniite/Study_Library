---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_zoho/03_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-zoho"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Zoho using Azure Data Factory or Synapse Analytics (Preview) - Linked service properties

[← Create a linked service to Zoho using UI](<02_Create_a_linked_service_to_Zoho_us.md>) · [Dataset properties →](<04_Dataset_properties.md>) · section 3/5 of [Copy data from Zoho using Azure Data Factory or Synapse Analytics (Preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to copy data from Zoho to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-zoho](https://learn.microsoft.com/en-us/azure/data-factory/connector-zoho); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following properties are supported for Zoho linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property must be set to: **Zoho** | Yes |
| connectionProperties | A group of properties that defines how to connect to Zoho. | Yes |
| ***Under `connectionProperties`:*** | | |
| endpoint | The endpoint of the Zoho server (`crm.zoho.com/crm/private`). | Yes |
| authenticationType | Allowed values are `OAuth_2.0` and `Access Token`. | Yes |
| clientId | The client ID associated with your Zoho application. | Yes for OAuth 2.0 authentication | 
| clientSecret | The clientsecret associated with your Zoho application. Mark this field as a SecureString to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). | Yes for OAuth 2.0 authentication | 
| refreshToken | The OAuth 2.0 refresh token associated with your Zoho application, used to refresh the access token when it expires. Refresh token will never expire. To get a refresh token, you must request the `offline` access_type, learn more from [this article](https://www.zoho.com/crm/developer/docs/api/auth-request.html). <br>Mark this field as a SecureString to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>).| Yes for OAuth 2.0 authentication |
| accessToken | The access token for Zoho authentication. Mark this field as a SecureString to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). | Yes |
| useEncryptedEndpoints | Specifies whether the data source endpoints are encrypted using HTTPS. The default value is true.  | No |
| useHostVerification | Specifies whether to require the host name in the server's certificate to match the host name of the server when connecting over TLS. The default value is true.  | No |
| usePeerVerification | Specifies whether to verify the identity of the server when connecting over TLS. The default value is true.  | No |

**Example: OAuth 2.0 authentication**

```json
{
    "name": "ZohoLinkedService",
    "properties": {
        "type": "Zoho",
        "typeProperties": {
            "connectionProperties": { 
                "authenticationType":"OAuth_2.0", 
                "endpoint": "crm.zoho.com/crm/private", 
                "clientId": "<client ID>", 
                "clientSecret": {
                    "type": "SecureString",
                    "value": "<client secret>"
                },
                "accessToken": {
                    "type": "SecureString",
                    "value": "<access token>"
                }, 
                "refreshToken": {
                    "type": "SecureString",
                    "value": "<refresh token>"
                }, 
                "useEncryptedEndpoints": true,
                "useHostVerification": true, 
                "usePeerVerification": true
            }
        }
    }
}
```

**Example: access token authentication**

```json
{
    "name": "ZohoLinkedService",
    "properties": {
        "type": "Zoho",
        "typeProperties": {
            "connectionProperties": { 
                "authenticationType":"Access Token", 
                "endpoint": "crm.zoho.com/crm/private", 
                "accessToken": {
                    "type": "SecureString",
                    "value": "<access token>"
                }, 
                "useEncryptedEndpoints": true, 
                "useHostVerification": true, 
                "usePeerVerification": true
            }
        }
    }
}
```
