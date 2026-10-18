---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push/02_Create_a_deployment_package"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions - Create a deployment package

[← Package deployment by hosting plan](<01_Package_deployment_by_hosting_plan.md>) · [Deploy a package →](<03_Deploy_a_package.md>) · section 2/10 of [Package-based deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In most cases, you don't need to create the deployment package yourself. These tool-based deployment methods create the package as part of the publishing process:

- The Azure Functions Core Tools [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) command.
- [Visual Studio Code publishing](<../../04_Languages_and_Development/functions_develop_vs_code/_index.md>).
- [Visual Studio publishing](<../../04_Languages_and_Development/functions_develop_vs/07_Publish_to_Azure.md#publish-to-azure>).
- [GitHub Actions deployment](<../functions_how_to_github_actions/_index.md>), which packages the configured project path.

For [Azure Pipelines deployment](<../functions_how_to_azure_devops.md>), the pipeline build steps create the .zip archive and pass it to the `AzureFunctionApp` deployment task.

When you need to work directly with a ready-to-run deployment package, [create the package by using `func pack`](<../../04_Languages_and_Development/functions_run_local/07_Publish_to_Azure.md#create-a-deployment-package>). For example, create the package yourself when you deploy by using an [external package URL](<../functions_deployment_technologies/_index.md>).

You can also create the .zip archive manually. When you create the archive manually, follow these package structure requirements.

### Deployment package requirements

The zip archive you deploy must contain all of the files needed to run your function app. You can manually create a zip archive from the contents of a Functions project folder using built-in .zip compression functionality or non-Microsoft tools.

The archive must include the [host.json](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-host-json) file at the root of the extracted folder. The selected language stack for the function app creates other requirements:

* [.NET (isolated worker model)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#deployment-payload)
* [.NET (in-process model)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library#functions-class-library-project)
* [Java](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-java#folder-structure)
* [JavaScript](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node#folder-structure)
* [TypeScript](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node#folder-structure)
* [PowerShell](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-powershell#folder-structure)
* [Python](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#folder-structure)

> **Important**
> For languages that generate compiled output for deployment, make sure to compress the contents of the output folder you plan to publish and not the entire project folder. When Functions extracts the contents of the zip archive, the `host.json` file must exist in the root of the package.

A zip deployment process extracts the .zip archive's files and folders in the `wwwroot` directory. If you include the parent directory when creating the archive, the system doesn't find the files it expects to see in `wwwroot`.
