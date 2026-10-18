---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_database_for_postgresql/06_Linked_service_properties_System_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Database for PostgreSQL using Azure Data Factory or Synapse Analytics - Linked service properties - System-assigned managed identity authentication

[← Linked service properties - Basic authentication](<05_Linked_service_properties_Basic_au.md>) · [Linked service properties - User-assigned managed identity authentication →](<07_Linked_service_properties_User_ass.md>) · section 6/13 of [Copy and transform data in Azure Database for PostgreSQL using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - Learn how to copy and transform data in Azure Database for PostgreSQL using Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A data factory or Synapse workspace can be associated with a [System-assigned managed identity](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity#system-assigned-managed-identity) that represents the service when authenticating to other resources in Azure. You can use this managed identity for Azure database for PostgreSQL authentication. The designated factory or Synapse workspace can access and copy data from or to your database by using this identity.

To use System-assigned managed identity, follow the steps:

1. A data factory or Synapse workspace can be associated with a system-assigned managed identity. Learn More, [Generate system-assigned managed identity](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-service-identity#generate-managed-identity)

1. The Azure data for PostgreSQL with System assigned managed identity **On**.

    ![Screenshot of the system assigned managed identity configuration in the Azure database for PostgreSQL server.](<../../_media/system_managed_identity_configuration_c61dab.png>)

1.  In your Azure Database for PostgreSQL resource under **Security**
    1. Select **Authentication**
    1. Select either **Microsoft Entra authentication only** or **PostgreSQL and Microsoft Entra authentication** Authentication method.
    1. Select **+ Add Microsoft Entra administrators**
    1. Add the system-assigned managed identity for the Azure Data Factory resource as one of the **Microsoft Entra Administrators** 
        
       ![Screenshot of adding system assigned managed identity in the Azure Database for PostgreSQL configuration.](<../../_media/system_assigned_managed_identity_adding_1446d3.png>)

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
            "authenticationType": "SystemAssignedManagedIdentity"
        }
    }
}
```
> **Note**
> This authentication type is not supported on the self-hosted integration runtime.
