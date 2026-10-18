---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_microsoft_fabric_warehouse/02_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Microsoft Fabric Warehouse using Azure Data Factory or Azure Synapse Analytics - Linked service properties

[← Supported capabilities](<01_Supported_capabilities.md>) · [Create a Microsoft Fabric Warehouse linked service using UI →](<03_Create_a_Microsoft_Fabric_Warehous.md>) · section 2/9 of [Copy and transform data in Microsoft Fabric Warehouse using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn how to copy and transform data to and from Microsoft Fabric Warehouse using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse](https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Microsoft Fabric Warehouse connector supports the following authentication types. See the corresponding sections for details:

- [Service principal authentication](#service-principal-authentication)
- [System-assigned managed identity authentication](#managed-identity)
- [User-assigned managed identity authentication](#user-assigned-managed-identity-authentication)

### Service principal authentication

To use service principal authentication, follow these steps.

1. [Register an application with the Microsoft Identity platform](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/quickstart-register-app) and [add a client secret](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/develop/quickstart-register-app#add-a-client-secret). Afterwards, make note of these values, which you use to define the linked service:

    - Application (client) ID, which is the service principal ID in the linked service.
    - Client secret value, which is the service principal key in the linked service.
    - Tenant ID

1. Grant the service principal at least the **Contributor** role in Microsoft Fabric workspace. Follow the steps in [Grant permissions in Microsoft Fabric workspace](#grant-permissions-in-microsoft-fabric-workspace).

These properties are supported for the linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The type property must be set to **Warehouse**. |Yes |
| endpoint | The endpoint of Microsoft Fabric Warehouse server. | Yes |
| workspaceId | The Microsoft Fabric workspace ID. | Yes |
| artifactId | The Microsoft Fabric Warehouse object ID. | Yes |
| tenant | Specify the tenant information (domain name or tenant ID) under which your application resides. Retrieve it by hovering the mouse in the upper-right corner of the Azure portal. | Yes |
| servicePrincipalId | Specify the application's client ID. | Yes |
| servicePrincipalCredentialType | The credential type to use for service principal authentication. Allowed values are **ServicePrincipalKey** and **ServicePrincipalCert**. | Yes |
| servicePrincipalCredential | The service principal credential. <br/> When you use **ServicePrincipalKey** as the credential type, specify the application's client secret value. Mark this field as **SecureString** to store it securely, or [reference a secret stored in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). <br/> When you use **ServicePrincipalCert** as the credential, reference a certificate in Azure Key Vault, and ensure the certificate content type is **PKCS #12**.| Yes |
| connectVia | The [integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) to be used to connect to the data store. You can use the Azure integration runtime or a self-hosted integration runtime if your data store is in a private network. If not specified, the default Azure integration runtime is used. |No |

**Example: using service principal key authentication**

You can also store service principal key in Azure Key Vault.

```json
{
    "name": "MicrosoftFabricWarehouseLinkedService",
    "properties": {
        "type": "Warehouse",
        "typeProperties": {
            "endpoint": "<Microsoft Fabric Warehouse server endpoint>",
            "workspaceId": "<Microsoft Fabric workspace ID>",
            "artifactId": "<Microsoft Fabric Warehouse object ID>",
            "tenant": "<tenant info, e.g. microsoft.onmicrosoft.com>",
            "servicePrincipalId": "<service principal id>",
            "servicePrincipalCredentialType": "ServicePrincipalKey",
            "servicePrincipalCredential": {
                "type": "SecureString",
                "value": "<service principal key>"
            }   
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```

### <a name="managed-identity"></a> System-assigned managed identity authentication

A data factory or Synapse pipeline can be associated with a [system-assigned managed identity for Azure resources](<../../12_Security/data_factory_service_identity/03_System_assigned_managed_identity.md#system-assigned-managed-identity>), which represents that resource for authentication to other Azure services. You can directly use this system-assigned managed identity for Microsoft Fabric Warehouse authentication, which is similar to using your own service principal. It allows this designated resource to access and copy data from or to Microsoft Fabric Warehouse. To learn more about managed identities for Azure resources, see [Managed identities for Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/overview).

To use managed identities for Azure resource authentication, follow these steps:

1. [Retrieve system-assigned managed identity information](<../../12_Security/data_factory_service_identity/_index.md>) by copying the value of the system-assigned managed identity object ID generated along with your factory or Synapse workspace.

2. Grant the system-assigned managed identity at least the **Contributor** role in Microsoft Fabric workspace. Follow the steps in [Grant permissions in Microsoft Fabric workspace](#grant-permissions-in-microsoft-fabric-workspace)

These properties are supported for a Microsoft Fabric Warehouse linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The **type** property must be set to **Warehouse**. | Yes |
| endpoint | The endpoint of Microsoft Fabric Warehouse server. | Yes |
| workspaceId | The Microsoft Fabric workspace ID. | Yes |
| artifactId |  The Microsoft Fabric Warehouse object ID. | Yes |
| connectVia | The [integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) to be used to connect to the data store. You can use the Azure integration runtime or a self-hosted integration runtime if your data store is in a private network. If not specified, the default Azure integration runtime is used. |No |

**Example:**

```json
{
    "name": "MicrosoftFabricWarehouseLinkedService",
    "properties": {
        "type": "Warehouse",
        "typeProperties": {
            "endpoint": "<Microsoft Fabric Warehouse server endpoint>",
            "workspaceId": "<Microsoft Fabric workspace ID>",
            "artifactId": "<Microsoft Fabric Warehouse object ID>",
            "authenticationType": "SystemAssignedManagedIdentity"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```
> **Note**
> This authentication type is not supported on the self-hosted integration runtime.

### User-assigned managed identity authentication

A data factory can be assigned with one or multiple [user-assigned managed identities](<../../12_Security/data_factory_service_identity/04_User_assigned_managed_identity.md#user-assigned-managed-identity>). You can use this user-assigned managed identity for Microsoft Fabric Warehouse authentication, which allows to access and copy data from or to Microsoft Fabric Warehouse. To learn more about managed identities for Azure resources, see [Managed identities for Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/overview).

 To use user-assigned managed identity authentication, follow these steps:

1. [Create one or multiple user-assigned managed identities](https://learn.microsoft.com/en-us/azure/data-factory/../active-directory/managed-identities-azure-resources/how-to-manage-ua-identity-portal).

1. Grant the user-assigned managed identity at least the **Contributor** role in Microsoft Fabric workspace. Follow the steps in [Grant permissions in Microsoft Fabric workspace](#grant-permissions-in-microsoft-fabric-workspace).
     
1. Assign one or multiple user-assigned managed identities to your data factory and [create credentials](<../../12_Security/credentials.md>) for each user-assigned managed identity. 

These properties are supported for a Microsoft Fabric Warehouse linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type | The **type** property must be set to **Warehouse**. | Yes |
| endpoint | The endpoint of Microsoft Fabric Warehouse server. | Yes |
| workspaceId | The Microsoft Fabric workspace ID. | Yes |
| artifactId |  The Microsoft Fabric Warehouse object ID. | Yes |
| credentials | Specify the user-assigned managed identity as the credential object. | Yes |
| connectVia | The [integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) to be used to connect to the data store. You can use the Azure integration runtime or the self-hosted integration runtime (if your data store is in a private network). If this property isn't specified, the service uses the default Azure integration runtime. | No |

**Example:**

```json
{
    "name": "MicrosoftFabricWarehouseLinkedService",
    "properties": {
        "type": "Warehouse",
        "typeProperties": {
            "endpoint": "<Microsoft Fabric Warehouse server endpoint>",            
            "workspaceId": "<Microsoft Fabric workspace ID>",
            "artifactId": "<Microsoft Fabric Warehouse object ID>",
            "authenticationType": "UserAssignedManagedIdentity",
            "credential": {
                "referenceName": "credential1",
                "type": "CredentialReference"
            }
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```

### Grant permissions in Microsoft Fabric workspace

You need to grant the service principal/system-assigned managed identity/user-assigned managed identity at least the **Contributor** role in Microsoft Fabric workspace. Follow these steps:

1. Go to your Microsoft Fabric workspace, select **Manage access** on the top bar. Then select **Add people or groups**.

    ![Screenshot shows selecting Fabric workspace Manage access.](<../../_media/fabric_workspace_manage_access_733f06.png>) 
    ![ Screenshot shows Fabric workspace Manage access pane.](<../../_media/manage_access_pane_f51f08.png>) 

1. In **Add people** pane, enter your service principal/system-assigned managed identity/user-assigned managed identity name, and select it from the drop-down list.

1. Specify the role as **Contributor** or higher (Admin, Member), then select **Add**.
    
    ![Screenshot shows adding Fabric workspace role.](<../../_media/select_workspace_role_e1f7b6.png>) 

1. Your service principal/system-assigned managed identity/user-assigned managed is displayed on **Manage access** pane.
