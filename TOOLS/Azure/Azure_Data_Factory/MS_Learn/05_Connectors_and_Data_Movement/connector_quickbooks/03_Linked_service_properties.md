---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_quickbooks/03_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from QuickBooks Online by using Azure Data Factory or Azure Synapse Analytics - Linked service properties

[← Create a linked service to QuickBooks by using the UI](<02_Create_a_linked_service_to_QuickBo.md>) · [Dataset properties →](<04_Dataset_properties.md>) · section 3/6 of [Copy data from QuickBooks Online by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to copy data from QuickBooks Online to supported sink data stores by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks](https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The QuickBooks connector now supports version 2.0. To upgrade your QuickBooks connector from version 1.0 to version 2.0, refer to the [procedure later in this article](#upgrade-the-quickbooks-connector-from-version-10-to-version-20). The following sections describe the property details for the two versions.

### Version 2.0

The QuickBooks linked service supports the following properties for connector version 2.0:

| Property | Description | Required |
|:--- |:--- |:--- |
| `type` | The type of the linked service. It must be set to `QuickBooks`. | Yes |
| `version` | The version that you specify. The value is `2.0`. | Yes |
| `endpoint` | The endpoint of the QuickBooks Online server. The value is `quickbooks.api.intuit.com`.  | Yes |
| `companyId` | The company ID of the QuickBooks company to authorize. For info about how to find the company ID, see the [QuickBooks Online help topic](https://quickbooks.intuit.com/community/Getting-Started/How-do-I-find-my-Company-ID/m-p/185551). | Yes |
| `consumerKey` | The client ID of your QuickBooks Online application for OAuth 2.0 authentication. [Learn more](https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0#obtain-oauth2-credentials-for-your-app). | Yes |
| `consumerSecret` | The client secret of your QuickBooks Online application for OAuth 2.0 authentication. Mark this field as `SecureString` to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). | Yes |
| `refreshToken` | The OAuth 2.0 refresh token associated with the QuickBooks application. [Learn more](https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0#obtain-oauth2-credentials-for-your-app). Mark this field as `SecureString` to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). <br><br/>The refresh token expires after 180 days, so customers need to update it regularly.| Yes |

Here's an example:

```json
{
    "name": "QuickBooksLinkedService",
    "properties": {
        "type": "QuickBooks",
        "version": "2.0",
        "typeProperties": {
            "endpoint": "quickbooks.api.intuit.com",
            "companyId": "<company id>",
            "consumerKey": "<consumer key>", 
            "consumerSecret": {
                 "type": "SecureString",
                 "value": "<clientSecret>"
            },
            "refreshToken": {
                "type": "SecureString",
                "value": "<refresh token>"
            }
        }
    }
}
```

### Version 1.0

The QuickBooks linked service supports the following properties for connector version 1.0:

| Property | Description | Required |
|:--- |:--- |:--- |
| `type` | The type of the linked service. It must be set to `QuickBooks`. | Yes |
| `connectionProperties` | A group of properties that define how to connect to QuickBooks. | Yes |
| Under `connectionProperties`: | | |
| `endpoint` | The endpoint of the QuickBooks Online server. The value is `quickbooks.api.intuit.com`.  | Yes |
| `companyId` | The company ID of the QuickBooks company to authorize. For info about how to find the company ID, see the [QuickBooks Online help topic](https://quickbooks.intuit.com/community/Getting-Started/How-do-I-find-my-Company-ID/m-p/185551). | Yes |
| `consumerKey` | The client ID of your QuickBooks Online application for OAuth 2.0 authentication. [Learn more](https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0#obtain-oauth2-credentials-for-your-app). | Yes |
| `consumerSecret` | The client secret of your QuickBooks Online application for OAuth 2.0 authentication. Mark this field as `SecureString` to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). | Yes |
| `refreshToken` | The OAuth 2.0 refresh token associated with the QuickBooks application. [Learn more](https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0#obtain-oauth2-credentials-for-your-app). Mark this field as `SecureString` to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). <br><br/>The refresh token expires after 180 days, so customers need to update it regularly.| Yes |
| `useEncryptedEndpoints` | Specifies whether the data source endpoints are encrypted via HTTPS. The default value is `true`.  | No |

Here's an example:

```json
{
    "name": "QuickBooksLinkedService",
    "properties": {
        "type": "QuickBooks",
        "typeProperties": {
            "connectionProperties": {
                "endpoint": "quickbooks.api.intuit.com",
                "companyId": "<company id>",
                "consumerKey": "<consumer key>", 
                "consumerSecret": {
                     "type": "SecureString",
                     "value": "<clientSecret>"
              },
                "refreshToken": {
                     "type": "SecureString",
                     "value": "<refresh token>"
              },
                "useEncryptedEndpoints": true
            }
        }
    }
}
```

### Handling refresh tokens for the linked service

When you use the QuickBooks Online connector in a linked service, it's important to manage OAuth 2.0 refresh tokens from QuickBooks correctly.

The linked service uses a refresh token to obtain new access tokens. However, QuickBooks Online periodically updates the refresh token. This action invalidates the previous token.

The linked service doesn't automatically update the refresh token in Azure Key Vault, so you need to manage updating the refresh token to ensure uninterrupted connectivity. Otherwise, you might encounter authentication failures after the refresh token expires.

You can manually update the refresh token in Azure Key Vault based on the QuickBooks Online policy for expiry of refresh tokens. Another approach is to automate updates by using a scheduled task or an [Azure function](https://github.com/Azure-Samples/serverless-keyvault-secret-rotation-handling) that checks for a new refresh token and updates it in Azure Key Vault.
