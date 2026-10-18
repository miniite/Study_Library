---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_databricks_delta_lake/04_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to and from Azure Databricks Delta Lake using Azure Data Factory or Azure Synapse Analytics - Linked service properties

[← Create a linked service to Azure Databricks Delta Lake using UI](<03_Create_a_linked_service_to_Azure_D.md>) · [Dataset properties →](<05_Dataset_properties.md>) · section 4/7 of [Copy data to and from Azure Databricks Delta Lake using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to copy data to and from Azure Databricks Delta Lake by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Azure Databricks Delta Lake connector supports the following authentication types. See the corresponding sections for details.

- [Access token](#access-token)
- [System-assigned managed identity authentication](#managed-identity)
- [User-assigned managed identity authentication](#user-assigned-managed-identity-authentication)

### Access token

The following properties are supported for the Azure Databricks Delta Lake linked service:

| Property    | Description                                                  | Required |
| :---------- | :----------------------------------------------------------- | :------- |
| type        | The type property must be set to **AzureDatabricksDeltaLake**. | Yes      |
| domain      | Specify the Azure Databricks workspace URL, e.g. `https://adb-xxxxxxxxx.xx.azuredatabricks.net`. |          |
| clusterId   | Specify the cluster ID of an existing cluster. It should be an already created Interactive Cluster. <br>You can find the Cluster ID of an Interactive Cluster on Databricks workspace -> Clusters -> Interactive Cluster Name -> Configuration -> Tags. [Learn more](https://learn.microsoft.com/en-us/azure/databricks/clusters/configure#cluster-tags). |          |
| accessToken | Access token is required for the service to authenticate to Azure Databricks. Access token needs to be generated from the databricks workspace. More detailed steps to find the access token can be found [here](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/api/latest/authentication#generate-token). |          |
| connectVia  | The [integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) that is used to connect to the data store. You can use the Azure integration runtime or a self-hosted integration runtime (if your data store is located in a private network). If not specified, it uses the default Azure integration runtime. | No       |

**Example:**

```json
{
    "name": "AzureDatabricksDeltaLakeLinkedService",
    "properties": {
        "type": "AzureDatabricksDeltaLake",
        "typeProperties": {
            "domain": "https://adb-xxxxxxxxx.xx.azuredatabricks.net",
            "clusterId": "<cluster id>",
            "accessToken": {
                "type": "SecureString", 
                "value": "<access token>"
          	}
        }
    }
}
```

### <a name="managed-identity"></a> System-assigned managed identity authentication

To learn more about system-assigned managed identities for Azure resources, see [system-assigned managed identity for Azure resources](<../../12_Security/data_factory_service_identity/03_System_assigned_managed_identity.md#system-assigned-managed-identity>).

To use system-assigned managed identity authentication, follow these steps to grant permissions:

1. [Retrieve the managed identity information](<../../12_Security/data_factory_service_identity/_index.md>) by copying the value of the **managed identity object ID** generated along with your data factory or Synapse workspace.

2. Grant the managed identity the correct permissions in Azure Databricks. In general, you must grant at least the **Contributor** role to your system-assigned managed identity in **Access control (IAM)** of Azure Databricks.

The following properties are supported for the Azure Databricks Delta Lake linked service:

| Property    | Description                                                  | Required |
| :---------- | :----------------------------------------------------------- | :------- |
| type        | The type property must be set to **AzureDatabricksDeltaLake**. | Yes      |
| domain      | Specify the Azure Databricks workspace URL, e.g. `https://adb-xxxxxxxxx.xx.azuredatabricks.net`. | Yes       |
| clusterId   | Specify the cluster ID of an existing cluster. It should be an already created Interactive Cluster. <br>You can find the Cluster ID of an Interactive Cluster on Databricks workspace -> Clusters -> Interactive Cluster Name -> Configuration -> Tags. [Learn more](https://learn.microsoft.com/en-us/azure/databricks/clusters/configure#cluster-tags). | Yes         |
| workspaceResourceId | Specify the workspace resource ID of your Azure Databricks.| Yes     |
| connectVia  | The [integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) that is used to connect to the data store. You can use the Azure integration runtime or a self-hosted integration runtime (if your data store is located in a private network). If not specified, it uses the default Azure integration runtime. | No       |

**Example:**
```json
{
    "name": "AzureDatabricksDeltaLakeLinkedService",
    "properties": {
        "type": "AzureDatabricksDeltaLake",
        "typeProperties": {
            "domain": "https://adb-xxxxxxxxx.xx.azuredatabricks.net",
            "clusterId": "<cluster id>",
            "workspaceResourceId": "<workspace resource id>"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```

### User-assigned managed identity authentication

To learn more about user-assigned managed identities for Azure resources, see [user-assigned managed identities](<../../12_Security/data_factory_service_identity/04_User_assigned_managed_identity.md#user-assigned-managed-identity>)

To use user-assigned managed identity authentication, follow these steps:

1. [Create one or multiple user-assigned managed identities](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/how-to-manage-ua-identity-portal) and grant permission in your Azure Databricks. In general, you must grant at least the **Contributor** role to your user-assigned managed identity in **Access control (IAM)** of Azure Databricks.
     
2. Assign one or multiple user-assigned managed identities to your data factory or Synapse workspace, and [create credentials](<../../12_Security/credentials.md>) for each user-assigned managed identity.

The following properties are supported for the Azure Databricks Delta Lake linked service:

| Property    | Description                                                  | Required |
| :---------- | :----------------------------------------------------------- | :------- |
| type        | The type property must be set to **AzureDatabricksDeltaLake**. | Yes      |
| domain      | Specify the Azure Databricks workspace URL, e.g. `https://adb-xxxxxxxxx.xx.azuredatabricks.net`. | Yes       |
| clusterId   | Specify the cluster ID of an existing cluster. It should be an already created Interactive Cluster. <br>You can find the Cluster ID of an Interactive Cluster on Databricks workspace -> Clusters -> Interactive Cluster Name -> Configuration -> Tags. [Learn more](https://learn.microsoft.com/en-us/azure/databricks/clusters/configure#cluster-tags). | Yes         |
| credentials | Specify the user-assigned managed identity as the credential object. | Yes |
| workspaceResourceId | Specify the workspace resource ID of your Azure Databricks. | Yes     |
| connectVia  | The [integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) that is used to connect to the data store. You can use the Azure integration runtime or a self-hosted integration runtime (if your data store is located in a private network). If not specified, it uses the default Azure integration runtime. | No       |

**Example:**

```json
{
    "name": "AzureDatabricksDeltaLakeLinkedService",
    "properties": {
        "type": "AzureDatabricksDeltaLake",
        "typeProperties": {
            "domain": "https://adb-xxxxxxxxx.xx.azuredatabricks.net",
            "clusterId": "<cluster id>",
            "credential": {
                "referenceName": "credential1",
                "type": "CredentialReference"
            },
            "workspaceResourceId": "<workspace resource id>"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```
