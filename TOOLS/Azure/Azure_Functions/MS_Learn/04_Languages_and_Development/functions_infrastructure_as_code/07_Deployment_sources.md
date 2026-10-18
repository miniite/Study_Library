---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_infrastructure_as_code/07_Deployment_sources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate resource deployment for your function app in Azure Functions - Deployment sources

[← Create the function app](<06_Create_the_function_app.md>) · [Zip deployment package →](<08_Zip_deployment_package.md>) · section 7/17 of [Automate resource deployment for your function app in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/17)** - Learn how to build, validate, and use a Bicep file or an Azure Resource Manager template to deploy your function app and related Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the [`linuxFxVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>) site setting to request a specific Linux container to deploy to your app when you create it. To access images in a private repository, you need more settings. For more information, see [Application configuration](#application-configuration).    

> **Important**
> When you create your own containers, you're required to keep the base image of your container updated to the latest supported base image. Supported base images for Azure Functions are language-specific. See the [Azure Functions base image repos](https://mcr.microsoft.com/catalog?search=functions). 
>
> The Functions team is committed to publishing monthly updates for these base images. Regular updates include the latest minor version updates and security fixes for both the Functions runtime and languages. You should regularly update your container from the latest base image and redeploy the updated version of your container. For more information, see [Maintaining custom containers](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/container-concepts#maintaining-custom-containers).
Your Bicep file or ARM template can optionally also define a deployment for your function code. This deployment can include these methods:

+ [Zip deployment package](<../../08_Deployment_and_Integration/deployment_zip_push/_index.md>)
+ [Linux container](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>) 
The Flex Consumption plan maintains your project code in a zip-compressed package file in a blob storage container known as the _deployment container_. You can configure both the storage account and container used for deployment. For more information, see [Deployment](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/07_Deployment.md#deployment>). 

You must use [package deployment](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>) to publish your code package to the deployment container. During an ARM template or Bicep deployment, define a [package source](#deployment-package) that uses the literal `/onedeploy` extension resource name. If you instead upload your package directly to the container, the package isn't automatically deployed.

### Configure the deployment container

Set the specific storage account and container used for deployments, the authentication method, and credentials in the `functionAppConfig.deployment.storage` element of the `properties` for the site. The container and any application settings must exist when you create the app. For an example of how to create the storage container, see [Deployment storage container](#deployment-storage-container).

This example uses a system assigned managed identity to access the specified blob storage container, which is created elsewhere in the deployment:

**Bicep**

This example uses the [AVM for function apps](https://github.com/Azure/bicep-registry-modules/tree/main/avm/res/web/site). For the snippet in context, see [this deployment example](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/blob/main/IaC/bicep/main.bicep#L185).

**ARM template**

---

When you use managed identities, you must also enable the function app to access the storage account by using the identity, as shown in this example:

 ### [Bicep](#tab/bicep)

This example uses the [AVM for resource-scoped role assignment](https://github.com/Azure/bicep-registry-modules/tree/main/avm/ptn/authorization/resource-role-assignment). For the snippet in context, see [this deployment example](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/blob/main/IaC/bicep/rbac.bicep#L45).

**ARM template**

For a complete reference example, see [this ARM template](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/blob/main/IaC/armtemplate/azuredeploy.json).

---

This example requires you to know the GUID value for the role you're assigning. To get this ID value for any friendly role name, use the [az role definition list](https://learn.microsoft.com/en-us/cli/azure/role/definition#az-role-definition-list) command, as shown in this example: 

```azure-cli
az role definition list --output tsv --query "[?roleName=='Storage Blob Data Owner'].{name:name}"
```

When you use a connection string instead of managed identities, set the `authentication.type` to `StorageAccountConnectionString` and set `authentication.storageAccountConnectionStringName` to the name of the application setting that contains the deployment storage account connection string.  

### Deployment package

The Flex Consumption plan uses package deployment for your code project. The code package itself is the same as the package you use for ZIP deployment in other Functions hosting plans. However, the name of the package file must be `released-package.zip`.

To include a deployment package in your template, use the `/onedeploy` resource definition for the remote URL that contains the package. The Functions host must be able to access both this remote package source and the deployment container.

This example adds a package source to an existing app:

**Bicep**

```bicep
@description('The name of the function app.')
param functionAppName string

@description('The location into which the resources should be deployed.')
param location string = resourceGroup().location

@description('The zip content URL for released-package.zip.')
param packageUri string

resource functionAppName_OneDeploy 'Microsoft.Web/sites/extensions@2022-09-01' = {
  name: '${functionAppName}/onedeploy'
  location: location
  properties: {
    packageUri: packageUri
    remoteBuild: false 
  }
}
```
**ARM template**

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "functionAppName": {
      "type": "string",
      "metadata": {
        "description": "The name of the Azure Functions app."
      }
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]",
      "metadata": {
        "description": "The location into which the resources should be deployed."
      }
    },
    "packageUri": {
      "type": "string",
      "metadata": {
        "description": "The zip content URL for released-package.zip."
      }
    }
  },
  "resources": [
    {
      "name": "[concat(parameters('functionAppName'), '/onedeploy')]",
      "type": "Microsoft.Web/sites/extensions",
      "apiVersion": "2022-09-01",
      "location": "[parameters('location')]",
      "properties": {
        "packageUri": "[parameters('packageUri')]"
      }
    }
  ]
}
```
---

Your Bicep file or ARM template can optionally also define a deployment for your function code by using a [zip deployment package](<../../08_Deployment_and_Integration/deployment_zip_push/_index.md>).  
To successfully deploy your application by using Azure Resource Manager, you need to understand how resources are deployed in Azure. In most examples, you apply top-level configurations by using `siteConfig`. Set these configurations at a top level, because they convey information to the Functions runtime and deployment engine. The deployment engine requires top-level information before it applies the child `sourcecontrols/web` resource. Although you can configure these settings in the child-level `config/appSettings` resource, in some cases your function app must be deployed _before_ `config/appSettings` is applied.
