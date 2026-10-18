---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/07_Publish_to_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Publish to Azure

[← Run a local function](<06_Run_a_local_function.md>) · [Deploy project files →](<08_Deploy_project_files.md>) · section 7/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Functions Core Tools supports three types of deployment:

| Deployment type | Command | Description |
| ----- | ----- | ----- |
| Project files | [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) | Deploys function project files directly to your function app using [ZIP deployment](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>). |
| Azure Container Apps | `func azurecontainerapps deploy` | Deploys a containerized function app to an existing Container Apps environment. |
| Kubernetes cluster | `func kubernetes deploy` | Deploys your Linux function app as a custom Docker container to a Kubernetes cluster. | 

You must have either the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) or [Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell) installed locally to be able to publish to Azure from Core Tools. By default, Core Tools uses these tools to authenticate with your Azure account. 

If you don't have these tools installed, you need to instead [get a valid access token](https://learn.microsoft.com/en-us/cli/azure/account#az-account-get-access-token) to use during deployment. You can present an access token using the `--access-token` option in the deployment commands.

## Create a deployment package

Publishing commands, such as `func azure functionapp publish`, create the deployment package for you. Use the `func pack` command when you need a ready-to-run .zip file before deployment, such as when you deploy from an external package URL.

From the project root folder that contains the *host.json* file, run:

```console
func pack
```

By default, Core Tools builds the project when required and creates a .zip file named for the project root folder. To package a project in another folder, provide the folder path:

```console
func pack <PROJECT_FOLDER>
```

For all available options, see the [`func pack`](<../../11_Reference/functions_core_tools_reference/03_func_pack.md#func-pack>) reference.
