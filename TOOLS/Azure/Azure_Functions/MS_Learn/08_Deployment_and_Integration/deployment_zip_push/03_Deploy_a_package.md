---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push/03_Deploy_a_package"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions - Deploy a package

[← Create a deployment package](<02_Create_a_deployment_package.md>) · [Deploy a package →](<04_Deploy_a_package.md>) · section 3/10 of [Package-based deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Flex Consumption uses [package deployment](<../functions_deployment_technologies/_index.md>) to store a ready-to-run package in the app's deployment storage container. The app runs directly from this package. Don't set the `WEBSITE_RUN_FROM_PACKAGE` app setting.

Deploy the package by using [Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>), [Visual Studio Code](<../../04_Languages_and_Development/functions_develop_vs_code/_index.md>), or Azure CLI. These tools automatically select the correct package deployment behavior for a Flex Consumption app.

These tools perform a push deployment by sending the package to the app's deployment endpoint. For Flex Consumption, these clients send the package to `/api/publish` on the app's `scm` host. When the deployment endpoint is reachable only over a private endpoint, the computer, runner, or agent that performs the deployment must have network connectivity to and DNS resolution for the private deployment endpoint. The deployment service stores the processed package in the configured deployment container; directly uploading a package to this container doesn't deploy it. To deploy without pushing from the initiating client to the deployment endpoint, use a [Bicep or ARM template deployment](#deploy-by-using-bicep-or-an-azure-resource-manager-template) with a package URL that the deployment service can access.

### Deploy by using Azure CLI

Use the [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command to deploy a package:

```azurecli-interactive
az functionapp deployment source config-zip --resource-group <RESOURCE_GROUP> \
  --name <APP_NAME> --src <ZIP_FILE_PATH>
```

Add `--build-remote true` when the source project requires a remote build. Don't request a remote build for a package that `func pack` already built into a ready-to-run state, such as a Go deployment package.

To configure deployment storage or recover an earlier deployment, see [Create and manage function apps in the Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/03_Deploy_your_code_project.md#deploy-your-code-project>).
