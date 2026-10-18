---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_snowflake/04_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Snowflake V2 using Azure Data Factory or Azure Synapse Analytics - Linked service properties

[← Create a linked service to Snowflake using UI](<03_Create_a_linked_service_to_Snowfla.md>) · [Dataset properties →](<05_Dataset_properties.md>) · section 4/9 of [Copy and transform data in Snowflake V2 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn how to copy and transform data in Snowflake V2 using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake](https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These generic properties are supported for the Snowflake linked service:

| Property         | Description                                                  | Required |
| :--------------- | :----------------------------------------------------------- | :------- |
| type             | The type property must be set to **SnowflakeV2**.              | Yes      |
| version           | The version that you specify. Recommend upgrading to the latest version to take advantage of the newest enhancements.       | Yes for version 1.1     |
| accountIdentifier | The name of the account along with its organization. For example, myorg-account123.   | Yes |
| database | The default database used for the session after connecting. | Yes |
| warehouse | The default virtual warehouse used for the session after connecting. |Yes|
| authenticationType | Type of authentication used to connect to the Snowflake service. Allowed values are: **Basic** (Default) and  **KeyPair**. Refer to corresponding sections below on more properties and examples respectively.  | No |
| role | The default security role used for the session after connecting. | No |
| host | The host name of the Snowflake account. For example: `contoso.snowflakecomputing.com`. `.cn` is also supported.| No |
| connectVia | The [integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) that is used to connect to the data store. You can use the Azure integration runtime or a self-hosted integration runtime (if your data store is located in a private network). If not specified, it uses the default Azure integration runtime. | No |

You can set the following additional connection properties in the linked service depending on your case.

| Property | Description | Required | Default value |
|:--- |:--- |:--- |:--- |
| UseUtcTimestamps | Specify it to `false` to return TIMESTAMP_LTZ type and TIMESTAMP_TZ type in the correct time zone, and TIMESTAMP_NTZ type without time zone information. Specify it to `true` to return all Snowflake timestamp types in UTC.  | No | `false` |
| schema | Specifies the schema for the query session after connecting. | No | / |

This Snowflake connector supports the following authentication types. See the corresponding sections for details.

- [Basic authentication](#basic-authentication)
- [Key pair authentication](#key-pair-authentication)

### Basic authentication

To use **Basic** authentication, in addition to the generic properties that are described in the preceding section, specify the following properties:

| Property         | Description                                                  | Required |
| :--------------- | :----------------------------------------------------------- | :------- |
| user | Login name for the Snowflake user. | Yes |
| password | The password for the Snowflake user. Mark this field as a SecureString type to store it securely. You can also [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). | Yes |

**Example:**

```json
{
    "name": "SnowflakeV2LinkedService",
    "properties": {
        "type": "SnowflakeV2",
        "typeProperties": {
            "accountIdentifier": "<accountIdentifier>",
            "database": "<database>",
            "warehouse": "<warehouse>",
            "authenticationType": "Basic",
            "user": "<username>",
            "password": {
                "type": "SecureString",
                "value": "<password>"
            },
            "role": "<role>"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```

**Password in Azure Key Vault:**

```json
{
    "name": "SnowflakeV2LinkedService",
    "properties": {
        "type": "SnowflakeV2",
        "typeProperties": {
            "accountIdentifier": "<accountIdentifier>",
            "database": "<database>",
            "warehouse": "<warehouse>",
            "authenticationType": "Basic",
            "user": "<username>",
            "password": {
                "type": "AzureKeyVaultSecret",
                "store": { 
                    "referenceName": "<Azure Key Vault linked service name>",
                    "type": "LinkedServiceReference"
                }, 
                "secretName": "<secretName>"
            }
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```

### Key pair authentication

To use **Key pair** authentication, you need to configure and create a key pair authentication user in Snowflake by referring to [Key Pair Authentication & Key Pair Rotation](https://docs.snowflake.com/en/user-guide/key-pair-auth). Afterwards, make a note of the private key and the passphrase (optional), which you use to define the linked service.

In addition to the generic properties that are described in the preceding section, specify the following properties:

| Property         | Description                                                  | Required |
| :--------------- | :----------------------------------------------------------- | :------- |
| user | Login name for the Snowflake user. | Yes |
| privateKey | The private key used for the key pair authentication. <br/><br/>To ensure the private key is valid when sent to Azure Data Factory, and considering that the privateKey file includes newline characters (\n), it's essential to correctly format the privateKey content in its string literal form. This process involves adding \n explicitly to each newline.   | Yes |
| privateKeyPassphrase | The passphrase used for decrypting the private key, if it's encrypted.  | No |

**Example:**

```json
{
    "name": "SnowflakeV2LinkedService",
    "properties": {
        "type": "SnowflakeV2",
        "typeProperties": {
            "accountIdentifier": "<accountIdentifier>",
            "database": "<database>",
            "warehouse": "<warehouse>",
            "authenticationType": "KeyPair",
            "user": "<username>",
            "privateKey": {
                "type": "SecureString",
                "value": "<privateKey>"
            },
            "privateKeyPassphrase": { 
                "type": "SecureString",
                "value": "<privateKeyPassphrase>"
            },
            "role": "<role>"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```
> **Note**
> For mapping data flows, we recommend generating a new RSA private key using the PKCS#8 standard in PEM format (.p8 file).
