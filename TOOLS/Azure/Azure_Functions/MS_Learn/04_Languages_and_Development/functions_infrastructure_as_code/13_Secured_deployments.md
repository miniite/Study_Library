---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_infrastructure_as_code/13_Secured_deployments"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate resource deployment for your function app in Azure Functions - Secured deployments

[← Slot deployments](<12_Slot_deployments.md>) · [Function access keys →](<14_Function_access_keys.md>) · section 13/17 of [Automate resource deployment for your function app in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/17)** - Learn how to build, validate, and use a Bicep file or an Azure Resource Manager template to deploy your function app and related Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create your function app in a deployment where you secure one or more of the resources by integrating with virtual networks. A `Microsoft.Web/sites/networkConfig` resource defines virtual network integration for your function app. This integration depends on both the referenced function app and virtual network resources. Your function app might also depend on other private networking resources, such as private endpoints and routes. For more information, see [Azure Functions networking options](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>). 
These projects provide Bicep-based examples of how to deploy your function apps in a virtual network, including with network access restrictions:

+ [High-scale HTTP triggered function connects to an event hub secured by a virtual network](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/blob/main/README.md): An HTTP triggered function (.NET isolated worker mode) accepts calls from any source and then sends the body of those HTTP calls to a secure event hub running in a virtual network by using virtual network integration.
+ [Function is triggered by a Service Bus queue secured in a virtual network](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/blob/main/README.md): A Python function is triggered by a Service Bus queue secured in a virtual network. The queue is accessed in the virtual network using private endpoint. A virtual machine in the virtual network is used to send messages.  
When you create a deployment that uses a secured storage account, you must both explicitly set the `WEBSITE_CONTENTSHARE` setting and create the file share resource named in this setting. Make sure you create a `Microsoft.Storage/storageAccounts/fileServices/shares` resource by using the value of `WEBSITE_CONTENTSHARE`, as shown in this example ([ARM template](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-private-endpoints-storage-private-endpoints/azuredeploy.json#L467)|[Bicep file](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-private-endpoints-storage-private-endpoints/main.bicep#L351)). You also need to set the site property `vnetContentShareEnabled` to true. 

> **Note**
> When these settings aren't part of a deployment that uses a secured storage account, you see this error during deployment validation: `Could not access storage account using provided connection string`.

These projects provide both Bicep and ARM template examples of how to deploy your function apps in a virtual network, including with network access restrictions:

| Restricted scenario | Description |
| ---- | ---- |
| [Create a function app with virtual network integration](https://github.com/Azure-Samples/function-app-arm-templates/tree/main/function-app-vnet-integration) | You create your function app in a virtual network with full access to resources in that network. Inbound and outbound access to your function app isn't restricted. For more information, see [Virtual network integration](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>). |
| [Create a function app that accesses a secured storage account](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-storage-private-endpoints) | Your created function app uses a secured storage account, which Functions accesses by using private endpoints. For more information, see [Restrict your storage account to a virtual network](<../../06_Hosting_Scale_and_Networking/configure_networking_how_to/01_Restrict_your_storage_account_to_a.md#restrict-your-storage-account-to-a-virtual-network>). |
| [Create a function app and storage account that both use private endpoints](https://github.com/Azure-Samples/function-app-arm-templates/tree/main/function-app-private-endpoints-storage-private-endpoints) | Your created function app can only be accessed by using private endpoints, and it uses private endpoints to access storage resources. For more information, see [Private endpoints](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>). |

### Restricted network settings

You might also need to use these settings when your function app has network restrictions:

| Setting | Value |  Description |
| ---- |  ---- | ---- |
| [`WEBSITE_CONTENTOVERVNET`](<../../11_Reference/functions_app_settings/_index.md>) | `1` | Application setting that enables your function app to scale when the storage account is restricted to a virtual network. For more information, see [Restrict your storage account to a virtual network](<../../06_Hosting_Scale_and_Networking/functions_networking_options/17_Connecting_to_Azure_Services_throu.md#restrict-your-storage-account-to-a-virtual-network>).|
| [`vnetrouteallenabled`](<../../11_Reference/functions_app_settings/29_vnetContentShareEnabled.md#vnetrouteallenabled>) | `1` | Site setting that forces all traffic from the function app to use the virtual network. For more information, see [Regional virtual network integration](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>). This site setting supersedes the application setting [`WEBSITE_VNET_ROUTE_ALL`](<../../11_Reference/functions_app_settings/_index.md>). |

### Considerations for network restrictions

When you restrict access to the storage account through the private endpoints, you can't access the storage account through the portal or any device outside the virtual network. You can give access to your secured IP address or virtual network in the storage account by [Managing the default network access rule](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-network-security-set-default-access).
### Site-scoped certificates

Flex Consumption apps use _site-scoped certificates_, where TLS/SSL certificates are scoped to your individual function app rather than shared across all apps in the same webspace. Site-scoped certificates use the [`Microsoft.Web/sites/certificates`](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/sites/certificates) resource type, which is a child resource of the function app site. This is different from the webspace-level `Microsoft.Web/certificates` resource used by other hosting plans. For more information, see [Configure site-scoped certificates](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/17_Configure_site_scoped_certificates.md#configure-site-scoped-certificates>).

To use site-scoped certificates, you must first enable the feature on your function app by setting `siteScopedCertificatesEnabled` to `true` in the site `properties`:

**Bicep**

```bicep
resource functionApp 'Microsoft.Web/sites@2024-11-01' = {
  name: functionAppName
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: serverFarmResourceId
    siteScopedCertificatesEnabled: true
    functionAppConfig: {
      // ...other configuration...
    }
  }
}
```

**ARM template**

```json
{
  "type": "Microsoft.Web/sites",
  "apiVersion": "2024-11-01",
  "name": "[parameters('functionAppName')]",
  "location": "[parameters('location')]",
  "kind": "functionapp,linux",
  "identity": {
    "type": "SystemAssigned"
  },
  "properties": {
    "serverFarmId": "[resourceId('Microsoft.Web/serverfarms', parameters('functionPlanName'))]",
    "siteScopedCertificatesEnabled": true,
    "functionAppConfig": {
      // ...other configuration...
    }
  }
}
```

---

After the function app is created with site-scoped certificates enabled, you can add certificates as child resources using `Microsoft.Web/sites/certificates`. This example uploads a PFX certificate:

**Bicep**

```bicep
resource certificate 'Microsoft.Web/sites/certificates@2024-11-01' = {
  parent: functionApp
  name: 'my-certificate'
  location: location
  properties: {
    password: pfxPassword
    pfxBlob: pfxBlobBase64
  }
}
```

**ARM template**

```json
{
  "type": "Microsoft.Web/sites/certificates",
  "apiVersion": "2024-11-01",
  "name": "[concat(parameters('functionAppName'), '/my-certificate')]",
  "location": "[parameters('location')]",
  "dependsOn": [
    "[resourceId('Microsoft.Web/sites', parameters('functionAppName'))]"
  ],
  "properties": {
    "password": "[parameters('pfxPassword')]",
    "pfxBlob": "[parameters('pfxBlobBase64')]"
  }
}
```

---

To import a certificate from Azure Key Vault instead of uploading a PFX blob, use the `keyVaultId` and `keyVaultSecretName` properties:

**Bicep**

```bicep
resource kvCertificate 'Microsoft.Web/sites/certificates@2024-11-01' = {
  parent: functionApp
  name: 'my-kv-certificate'
  location: location
  properties: {
    keyVaultId: keyVaultId
    keyVaultSecretName: keyVaultSecretName
  }
}
```

**ARM template**

```json
{
  "type": "Microsoft.Web/sites/certificates",
  "apiVersion": "2024-11-01",
  "name": "[concat(parameters('functionAppName'), '/my-kv-certificate')]",
  "location": "[parameters('location')]",
  "dependsOn": [
    "[resourceId('Microsoft.Web/sites', parameters('functionAppName'))]"
  ],
  "properties": {
    "keyVaultId": "[parameters('keyVaultId')]",
    "keyVaultSecretName": "[parameters('keyVaultSecretName')]"
  }
}
```

---

For a complete end-to-end Bicep deployment example that includes site-scoped certificates, see the [Flex Consumption site-scoped certificates sample](https://github.com/Azure-Samples/Flex-Consumption-Site-Scoped-Certificates).
