---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push/04_Deploy_a_package"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions - Deploy a package

[← Deploy a package](<03_Deploy_a_package.md>) · [Deploy ZIP file with REST APIs →](<05_Deploy_ZIP_file_with_REST_APIs.md>) · section 4/10 of [Package-based deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Premium, Dedicated, and Consumption plan apps use the zip deployment API. The deployment service performs these actions:

- Delete files that remain from earlier deployments.
- Run deployment scripts and other deployment customizations.
- Write deployment logs.
- Sync function triggers.

> **Important**
> In a zip deployment, files from the previous deployment are deleted or updated when they were part of that deployment. The deployment process retains other files and directories in your function app that weren't part of the previous deployment. For implementation details, see the [zip deployment reference](https://github.com/projectkudu/kudu/wiki/Deploying-from-a-zip-file-or-url).

### Deploy by using Azure CLI

Use Azure CLI to trigger a push deployment. Push deploy a .zip file to your function app by using the [az functionapp deployment source config-zip](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command. To use this command, you must use Azure CLI version 2.0.21 or later. To see what Azure CLI version you're using, use the `az --version` command.

In the following command, replace the `<zip_file_path>` placeholder with the path to the location of your .zip file. Also, replace `<app_name>` with the unique name of your function app and replace `<resource_group>` with the name of your resource group.

```azurecli-interactive
az functionapp deployment source config-zip -g <resource_group> -n \
<app_name> --src <zip_file_path>
```

This command deploys project files from the .zip file to your function app in Azure and restarts the app.

When you're using Azure CLI on your local computer, `<zip_file_path>` is the path to the .zip file on your computer. You can also run Azure CLI in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/overview). When you use Cloud Shell, you must first upload your deployment .zip file to the Azure Files account that's associated with your Cloud Shell. In that case, `<zip_file_path>` is the storage location that your Cloud Shell account uses. For more information, see [Persist files in Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/persisting-shell-storage).
