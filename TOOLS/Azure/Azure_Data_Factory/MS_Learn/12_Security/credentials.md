---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/credentials"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/credentials"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Credentials in Azure Data Factory and Azure Synapse

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/credentials)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about using Azure credentials for Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/credentials](https://learn.microsoft.com/en-us/azure/data-factory/credentials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

## Prerequisites

Users must have the Managed Identity Operator (Azure RBAC) role or a custom role with **Microsoft.ManagedIdentity/userAssignedIdentities/*/assign/action** RBAC action to configure a user assigned managed identity as a credential. Additional RBAC is required to create and use credentials in Synapse. [Learn more](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/security/synapse-workspace-synapse-rbac-roles).

## Using credentials

We are introducing Credentials which can contain user-assigned managed identities, service principals, and also lists the system-assigned managed identity that you can use in the linked services that support Microsoft Entra authentication. It helps you consolidate and manage all your Microsoft Entra ID-based credentials.  

Below are the generic steps for using a **user-assigned managed identity** in the linked services for authentication. 

**Azure Data Factory**

1. If you do not have a user-assigned managed identity created in Azure, first create one in the Azure portal [Managed Identities](https://portal.azure.com/#blade/HubsExtension/BrowseResource/resourceType/Microsoft.ManagedIdentity%2FuserAssignedIdentities) page.

1. Associate the user-assigned managed identity to the data factory instance using Azure portal, SDK, PowerShell, REST API. The screenshot below used Azure portal (data factory blade) to associate the user-assigned managed identity.

   ![Screenshot showing how to use Azure portal to associate a user-assigned managed identity.](<../_media/uami_azure_portal_b3d65b.png>)

1. Create a **Credential** in data factory user interface interactively. You can select the user-assigned managed identity associated with the data factory in Step 1. 

   ![Screenshot showing the creation of new credentials.](<../_media/create_new_credential_8b9f10.png>)

   ![Screenshot showing the configuration of new credentials.](<../_media/user_assigned_credential_configuration_6e8d1f.png>)

1. Create a new linked service and select **User-assigned managed identity** under authentication

   ![Screenshot showing the new linked service with user-assigned managed identity authentication.](<../_media/create_new_linked_service_3df166.png>)

   ![Screenshot showing the new linked service configuration with User-Assigned Managed Identity and credentials selected.](<../_media/linked_service_credential_configuration_718edc.png>)

**Azure Synapse**

1. If you do not have a user-assigned managed identity created in Azure, first create one in the Azure portal [Managed Identities](https://portal.azure.com/#blade/HubsExtension/BrowseResource/resourceType/Microsoft.ManagedIdentity%2FuserAssignedIdentities) page.

1. Associate the user-assigned managed identity to the workspace using Azure portal, SDK, PowerShell, REST API. The screenshot below used Azure portal (Identity blade) to associate the user-assigned managed identity.

   ![Screenshot showing how to use Azure portal to associate a user-assigned managed identity.](<../_media/synapse_uami_azure_portal_40a749.png>)

1. Create a **Credential** in Synapse Studio interactively. You can select the user-assigned managed identity associated with the workspace in Step 1.

   ![Screenshot showing the creation of new credentials.](<../_media/synapse_create_new_credential_36c51f.png>)

   ![Screenshot showing the configuration of new credentials.](<../_media/user_assigned_credential_configuration_6e8d1f.png>)

1. Create a new linked service and select **User-assigned managed identity** under authentication

   ![Screenshot showing the new linked service with user-assigned managed identity authentication.](<../_media/synapse_create_new_linked_service_d6f7d6.png>)

   ![Screenshot showing the new linked service configuration with User-Assigned Managed Identity and credentials selected.](<../_media/linked_service_credential_configuration_718edc.png>)

---

## Managing credentials with scripts

You can use the [SDK](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.management.synapse?preserve-view=true&view=azure-dotnet-preview), [PowerShell](https://learn.microsoft.com/en-us/powershell/module/az.synapse/?context=%2Fazure%2Fsynapse-analytics%2Fcontext%2Fcontext&view=azps-9.1.0&preserve-view=true), and [REST APIs](https://learn.microsoft.com/en-us/rest/api/synapse/) for the above actions. An example of creating a user-assigned managed identity and assigning it permissions to a resource with Bicep/ARM is available in [this example](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.datafactory/data-factory-get-started). Linked services with user-assigned managed identity are currently not supported in Synapse Spark. 

## Related content

- [Managed identity](<data_factory_service_identity/_index.md>)

See the following topics that introduce when and how to use managed identity:

- [Store credential in Azure Key Vault](<store_credentials_in_key_vault.md>)
- [Copy data from/to Azure Data Lake Store using managed identities for Azure resources authentication](<../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/_index.md>)

See [Managed Identities for Azure Resources Overview](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/overview) for more background on managed identities for Azure resources, which data factory managed identity is based upon.
