---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs_code/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions by using Visual Studio Code - Prerequisites

[← overview](<_index.md>) · [Create an Azure Functions project →](<02_Create_an_Azure_Functions_project.md>) · section 1/16 of [Develop Azure Functions by using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/16)** - Learn how to develop and test Azure Functions by using the Azure Functions extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* [Visual Studio Code](https://code.visualstudio.com/) installed on one of the [supported platforms](https://code.visualstudio.com/docs/supporting/requirements#_platforms).

* [Azure Functions extension][Azure Functions extension for Visual Studio Code]. You can also install the [Azure Tools extension pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-node-azure-pack), which is recommended for working with Azure resources. 

* An active [Azure subscription](https://learn.microsoft.com/en-us/azure/azure-functions/../guides/developer/azure-developer-guide#understanding-accounts-subscriptions-and-billing). If you don't yet have an account, you can create one from the extension in Visual Studio Code. 

You also need these prerequisites to [run and debug your functions locally](#run-functions-locally). They're not required to just create or publish projects to Azure Functions.

+ The [Azure Functions Core Tools](<../functions_run_local/_index.md>), which enables an integrated local debugging experience. When you have the Azure Functions extension installed, the easiest way to install or update Core Tools is by running the `Azure Functions: Install or Update Azure Functions Core Tools` command from the command palette.
+ The [C# extension](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) for Visual Studio Code.

+ [.NET (CLI)](https://learn.microsoft.com/en-us/dotnet/core/tools/), which is included in the .NET SDK.
+ [Debugger for Java extension](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug).

+ [Java](https://learn.microsoft.com/en-us/azure/developer/java/fundamentals/java-support-on-azure), one of the [supported versions](<../functions_reference_java/04_Java_versions.md#java-versions>).

+ [Maven 3 or later](https://maven.apache.org/).
+ [Node.js](https://nodejs.org/), one of the [supported versions](<../functions_reference_node/20_Node_version.md#node-version>). Use the `node --version` command to check your version.
+ [PowerShell 7.6](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell) recommended. For version information, see [PowerShell versions](<../functions_reference_powershell/07_PowerShell_versions.md#powershell-versions>).

+ [.NET 10 runtime](https://dotnet.microsoft.com/download/dotnet/10.0).

+ The [PowerShell extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell). 
+ [Python](https://www.python.org/downloads/), one of the [supported versions](<../functions_reference_python/13_Running_and_deploying.md#supported-python-versions>).

+ [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) for Visual Studio Code.
