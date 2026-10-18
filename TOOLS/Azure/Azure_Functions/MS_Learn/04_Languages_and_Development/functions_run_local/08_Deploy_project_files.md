---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/08_Deploy_project_files"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Deploy project files

[← Publish to Azure](<07_Publish_to_Azure.md>) · [Deploy containers →](<09_Deploy_containers.md>) · section 8/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To publish your local code to a function app in Azure, use the [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) command, as in the following example:

```console
func azure functionapp publish <FunctionAppName>
```

This command publishes project files from the current directory to `<FunctionAppName>` as a .zip deployment package. If the project requires compilation, it's done remotely during deployment. 
Java uses Maven to publish your local project to Azure instead of Core Tools. Use the following Maven command to publish your project to Azure: 

```
mvn azure-functions:deploy
```

When you run this command, Azure resources are created during the initial deployment based on the settings in your _pom.xml_ file. For more information, see [Deploy the function project to Azure](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/10_Deploy_the_function_project_to_Azu.md#deploy-the-function-project-to-azure>).
To publish your local Go code to a function app in Azure, use the [`func azure functionapp publish`](<../../11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish.md#func-azure-functionapp-publish>) command, as in the following example:

```console
func azure functionapp publish <FunctionAppName>
```

This command builds, packages, and deploys your Go project to `<FunctionAppName>`.
The following considerations apply to this kind of deployment:

+ Publishing overwrites existing files in the remote function app deployment.

+ You must have already [created a function app in your Azure subscription](<../../02_Quickstarts_and_Samples/functions_cli_samples.md#create>). Core Tools deploys your project code to this function app resource. To learn how to create a function app from the command prompt or terminal window using the Azure CLI or Azure PowerShell, see [Azure CLI Samples](<../../02_Quickstarts_and_Samples/functions_cli_samples.md#create>). You can also [create these resources in the Azure portal](<../functions_create_function_app_portal/_index.md>). You get an error when you try to publish to a `<FunctionAppName>` that doesn't exist in your subscription. 

+ A project folder might contain language-specific files and directories that shouldn't be published. Excluded items are listed in a *.funcignore* file in the root project folder. 

+ By default, you deploy your project so that it [runs from the deployment package](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#run-functions-from-the-deployment-package>). To disable this recommended deployment mode, use the [`--nozip` option][func azure functionapp publish].

+ A [remote build](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#remote-build>) is performed on compiled projects. This can be controlled by using the [`--no-build` option][func azure functionapp publish].  

+ Use the [`--publish-local-settings`][func azure functionapp publish] option to automatically create app settings in your function app based on values in the *local.settings.json* file.  

+ To publish to a specific named slot in your function app, use the [`--slot` option](<../../11_Reference/functions_core_tools_reference/11_func_azure_functionapp.md#func-azure-functionapp>).
