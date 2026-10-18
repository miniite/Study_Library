---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_process_guide/17_Deploy_to_Azure_Functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guide for running C# Azure Functions in the isolated worker model - Deploy to Azure Functions

[← Performance optimizations](<16_Performance_optimizations.md>) · [Debugging →](<18_Debugging.md>) · section 17/20 of [Guide for running C# Azure Functions in the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/20)** - Learn how to use the .NET isolated worker model to run your C# functions in Azure, which lets you run your functions on currently supported versions of .NET and .NET Framework.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you deploy your function code project to Azure, it must run in either a function app or in a Linux container. You must create the function app and other required Azure resources before you deploy your code.  

You can also deploy your function app in a Linux container. For more information, see [Working with containers and Azure Functions](<../../08_Deployment_and_Integration/functions_how_to_custom_container/_index.md>). 

### Create Azure resources

You can create your function app and other required resources in Azure by using one of these methods: 

+ [Visual Studio](<../functions_develop_vs/07_Publish_to_Azure.md#publish-to-azure>): Visual Studio can create resources for you during the code publishing process.
+ [Visual Studio Code](<../functions_develop_vs_code/_index.md>): Visual Studio Code can connect to your subscription, create the resources needed by your app, and then publish your code.
+ [Azure CLI](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/07_Create_supporting_Azure_resources.md#create-supporting-azure-resources-for-your-function>): Use the Azure CLI to create the required resources in Azure. 
+ [Azure PowerShell](<../../02_Quickstarts_and_Samples/create_resources_azure_powershell.md#create-a-serverless-function-app-for-c>): Use Azure PowerShell to create the required resources in Azure. 
+ [Deployment templates](<../functions_infrastructure_as_code/_index.md>): Use ARM templates and Bicep files to automate the deployment of the required resources to Azure. Make sure your template includes any [required settings](#deployment-requirements).
+ [Azure portal](<../functions_create_function_app_portal/_index.md>): Create the required resources in the [Azure portal](https://portal.azure.com).

### Publish your application

After creating your function app and other required resources in Azure, deploy the code project to Azure by using one of these methods:

+ [Visual Studio](<../functions_develop_vs/07_Publish_to_Azure.md#publish-to-azure>): Simple manual deployment during development. 
+ [Visual Studio Code](<../functions_develop_vs_code/_index.md>): Simple manual deployment during development.
+ [Azure Functions Core Tools](<../functions_run_local/_index.md>): Deploy project file from the command line.
+ [Continuous deployment](<../../08_Deployment_and_Integration/functions_continuous_deployment/_index.md>): Useful for ongoing maintenance, frequently to a [staging slot](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>). 
+ [Deployment templates](<../functions_infrastructure_as_code/08_Zip_deployment_package.md#zip-deployment-package>): You can use ARM templates or Bicep files to automate package deployments.

For more information, see [Deployment technologies in Azure Functions](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>).

#### Deployment payload

Many of the deployment methods use a zip archive. If you create the zip archive yourself, it must follow the structure outlined in this section. If it doesn't, your app might experience errors at startup.

The deployment payload should match the output of a `dotnet publish` command, though without the enclosing parent folder. The zip archive should be made from the following files:

- `.azurefunctions/`
- `extensions.json`
- `functions.metadata`
- `host.json`
- `worker.config.json`
- Your project executable (a console app)
- Other supporting files and directories peer to that executable

The build process generates these files, and you shouldn't edit them directly. 

>**Tip**
>You can use the `func pack` command in Core Tools to correctly generate a zip archive for deployment. Support for `func pack` is currently in preview.

When preparing a zip archive for deployment, compress only the contents of the output directory, not the enclosing directory itself. When the archive is extracted into the current working directory, the files listed earlier need to be immediately visible.

### Deployment requirements

To run .NET functions in the isolated worker model in Azure, you need to meet a few requirements. The requirements depend on the operating system:

**Windows**

+ Set [FUNCTIONS_WORKER_RUNTIME](<../../11_Reference/functions_app_settings/_index.md>) to `dotnet-isolated`.
+ Set [netFrameworkVersion](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#netframeworkversion>) to the desired version.

**Linux**

+ Set [FUNCTIONS_WORKER_RUNTIME](<../../11_Reference/functions_app_settings/_index.md>) to `dotnet-isolated`.
+ Set [`linuxFxVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>) to the [correct base image](<../../10_Migration_Guides/update_language_versions/02_Update_the_stack_configuration.md#update-the-stack-configuration>), like `DOTNET-ISOLATED|8.0`. 

---

When you create your function app in Azure using the methods in the previous section, these required settings are added for you. When you create these resources [by using ARM templates or Bicep files for automation](<../functions_infrastructure_as_code/_index.md>), you must make sure to set them in the template. 

<a id="net-aspire-preview"></a>

## Aspire

[Aspire](https://aspire.dev/get-started/what-is-aspire/) is a toolchain for building, running, debugging, and deploying distributed applications. You can add isolated worker model projects to an Aspire AppHost. For more information, see [Azure Functions with Aspire](<../aspire_integration/_index.md>) and [Set up Azure Functions in the AppHost](https://aspire.dev/integrations/cloud/azure/azure-functions/azure-functions-host/).
