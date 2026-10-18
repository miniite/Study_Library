---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push/06_Deploy_by_using_an_Azure_Resource"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions - Deploy by using an Azure Resource Manager template

[← Deploy ZIP file with REST APIs](<05_Deploy_ZIP_file_with_REST_APIs.md>) · [Run functions from the deployment package →](<07_Run_functions_from_the_deployment.md>) · section 6/10 of [Package-based deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the [Azure Resource Manager (ARM) template ZipDeploy extension](https://github.com/projectkudu/kudu/wiki/MSDeploy-VS.-ZipDeploy#zipdeploy) to push your .zip file to your function app.

### Example ZipDeploy ARM template

This template includes both a production and staging slot and deploys to one or the other. Typically, you use this template to deploy to the staging slot and then swap to get your new zip package running on the production slot.  

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "appServiceName": {
      "type": "string"
    },
    "deployToProduction": {
      "type": "bool",
      "defaultValue": false
    },
    "slot": {
      "type": "string",
      "defaultValue": "staging"
    },
    "packageUri": {
      "type": "secureString"
    }
  },
  "resources": [
    {
      "condition": "[parameters('deployToProduction')]",
      "type": "Microsoft.Web/sites/extensions",
      "apiVersion": "2021-02-01",
      "name": "[format('{0}/ZipDeploy', parameters('appServiceName'))]",
      "properties": {
        "packageUri": "[parameters('packageUri')]",
        "appOffline": true
      }
    },
    {
      "condition": "[not(parameters('deployToProduction'))]",
      "type": "Microsoft.Web/sites/slots/extensions",
      "apiVersion": "2021-02-01",
      "name": "[format('{0}/{1}/ZipDeploy', parameters('appServiceName'), parameters('slot'))]",
      "properties": {
        "packageUri": "[parameters('packageUri')]",
        "appOffline": true
      }
    }
  ]
}
```

For the initial deployment, you deploy directly to the production slot. For more information, see [Slot deployments](<../../04_Languages_and_Development/functions_infrastructure_as_code/12_Slot_deployments.md#slot-deployments>).
