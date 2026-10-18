---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_database_for_postgresql/07_Linked_service_properties_User_ass"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Database for PostgreSQL using Azure Data Factory or Synapse Analytics - Linked service properties - User-assigned managed identity authentication

[← Linked service properties - System-assigned managed identity authentication](<06_Linked_service_properties_System_a.md>) · [Linked service properties - Service principal authentication →](<08_Linked_service_properties_Service.md>) · section 7/13 of [Copy and transform data in Azure Database for PostgreSQL using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/13)** - Learn how to copy and transform data in Azure Database for PostgreSQL using Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A data factory or Synapse workspace can be associated with a [User-assigned managed identity](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity#user-assigned-managed-identity) that represents the service when authenticating to other resources in Azure. You can use this managed identity for Azure database for PostgreSQL authentication. The designated factory or Synapse workspace can access and copy data from or to your database by using this identity.

To use user-assigned managed identity authentication, in addition to the generic properties that are described in the preceding section, specify the following properties:

| Property | Description | Required |
|:--- |:--- |:--- |
| credential | Specify the user-assigned managed identity as the credential object. | Yes |

You also need to follow the steps:

1. Make sure to create on **User-assigned Managed Identity** resource on Azure portal. To learn more, go to [Manage user-assigned managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-manage-user-assigned-managed-identities?pivots=identity-mi-methods-azp)
1. Assign the **User-assigned Managed Identity** to your Azure database for PostgreSQL resource
    1. In your Azure database for PostgreSQL server resource, under **Security**
    1. Select **Authentication**
    1. Verify if Authentication method is **Microsoft Entra authentication only** or **PostgreSQL and Microsoft Entra authentication**
    1. Select **+ Add Microsoft Entra administrators** link and select your user-assigned managed identity

        ![Screenshot of the user-assigned managed identity configuration in the Azure database for PostgreSQL server.](<../../_media/user_managed_identity_postgresql_configu_4f1251.png>)

1. Assign the **User-assigned Managed Identity** to your Azure Data Factory resource
    1. Select **Settings** and then **Managed Identities**
    1. Under the **User assigned** tab. Select the **+ Add** link and select your user-managed identity

        ![Screenshot of the user-assigned managed identity configuration in the Azure Data Factory resource.](<../../_media/data_factory_user_identity_configuration_43e5a7.png>)

1. Configure an Azure database for PostgreSQL linked service.

Example:
```json
{
    "name": "AzurePostgreSqlLinkedService",
    "type": "Microsoft.DataFactory/factories/linkedservices",
    "properties": {
        "annotations": [],
        "type": "AzurePostgreSql",
        "version": "2.0",
        "typeProperties": {
            "server": "<server name>",
            "port": 5432,
            "database": "<database name>",
            "sslMode": 2,
            "authenticationType": "UserAssignedManagedIdentity",
            "credential": {
                "referenceName": "<your credential>",
                "type": "CredentialReference"
            }
        }
    }
}
```
