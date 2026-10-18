---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_local/01_Local_development_environments"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code and test Azure Functions locally - Local development environments

[← overview](<_index.md>) · [Local runtime and tools →](<02_Local_runtime_and_tools.md>) · section 1/7 of [Code and test Azure Functions locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to code and test Azure Functions on your local computer before you run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The way you develop functions on your local computer depends on your [language](<../supported_languages/_index.md>) and tooling preferences. Choose your preferred language at the [top of the article](#top).

>**Tip**
>All local development relies on the local Azure Functions runtime and tools (`func` CLI) to provide the Functions host for debugging in a local environment.

Use these development environments to code functions locally in your preferred language:

| Environment | Description |
|------------|-----------|
| [Visual Studio](<../functions_develop_vs/_index.md>) | The Azure Functions tools are included in the **Azure development** workload of [Visual Studio](https://www.visualstudio.com/vs/). You can compile and deploy your C# function code to Azure as a .NET class library. Includes the Core Tools for local testing. To learn more, see [Create your first C# function in Azure using Visual Studio](<../../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>).|
|[Visual Studio Code](<../functions_develop_vs_code/_index.md>)| The [Azure Functions extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) adds Functions support to Visual Studio Code. Requires the Core Tools. Supports development on Linux, macOS, and Windows. To learn more, see [Create your first function using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>). |
| [Command prompt or terminal](#local-runtime-and-tools) | Azure Functions provides a local runtime and tools that enable local development. Supports development on Linux, macOS, and Windows. To learn more, see [Create a C# function in Azure from the command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).|

| Environment | Description |
|------------|-----------|
| [Maven](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>) | Maven archetype uses Core Tools to enable development of Java functions. Supports development on Linux, macOS, and Windows. To learn more, see [Create your first function with Java and Maven](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>). |
|[Visual Studio Code](<../functions_develop_vs_code/_index.md>)| The [Azure Functions extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) adds Functions support to Visual Studio Code. Requires the Core Tools. Supports development on Linux, macOS, and Windows. To learn more, see [Create your first function using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>). |
| [IntelliJ IDEA](<../../02_Quickstarts_and_Samples/functions_create_maven_intellij/_index.md>) | Maven archetype and Core Tools lets you develop your functions using IntelliJ. For more information, see [Create your first Java function in Azure using IntelliJ](<../../02_Quickstarts_and_Samples/functions_create_maven_intellij/_index.md>). |
| [Eclipse](<../../02_Quickstarts_and_Samples/functions_create_maven_eclipse.md>) | Maven archetype and Core Tools lets you develop your functions using Eclipse. To learn more, see [Create your first Java function in Azure using Ecplise](<../../02_Quickstarts_and_Samples/functions_create_maven_eclipse.md>). |

| Environment | Description |
|------------|-----------|
|[Visual Studio Code](<../functions_develop_vs_code/_index.md>)| The [Azure Functions extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) adds Functions support to Visual Studio Code. Requires the Core Tools. Supports development on Linux, macOS, and Windows. To learn more, see [Create your first function using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>). |
| [Command prompt or terminal](#local-runtime-and-tools) | Azure Functions provides a local runtime and tools that enable local development. Supports development on Linux, macOS, and Windows. To learn more, see [Create a Node.js function in Azure from the command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).|

| Environment | Description |
|------------|-----------|
|[Visual Studio Code](<../functions_develop_vs_code/_index.md>)| The [Azure Functions extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) adds Functions support to Visual Studio Code. Requires the Core Tools. Supports development on Linux, macOS, and Windows. To learn more, see [Create your first function using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>). |
| [Command prompt or terminal](#local-runtime-and-tools) | Azure Functions provides a local runtime and tools that enable local development. Supports development on Linux, macOS, and Windows. To learn more, see [Create a PowerShell function in Azure from the command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).|

| Environment | Description |
|------------|-----------|
|[Visual Studio Code](<../functions_develop_vs_code/_index.md>)| The [Azure Functions extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) adds Functions support to Visual Studio Code. Requires the Core Tools. Supports development on Linux, macOS, and Windows. To learn more, see [Create your first function using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>). |
| [Command prompt or terminal](#local-runtime-and-tools) | Azure Functions provides a local runtime and tools that enable local development. Supports development on Linux, macOS, and Windows. To learn more, see [Create a Python function in Azure from the command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).|

Each of these local development environments lets you create function app projects and use predefined function templates to create new functions. Each environment uses the local Azure Functions runtime and tools so that you can test and debug your functions against the real Functions runtime on your own machine just as you would any other app. You can also publish your function app project from any of these environments to Azure.
