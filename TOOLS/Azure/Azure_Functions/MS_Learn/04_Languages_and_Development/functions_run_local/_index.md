---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools

**Learn page, split into 12 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two command-line tools that ship as `func.exe` for Azure Functions:

| | [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local) | [Azure Functions CLI](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-cli-develop-local) |
| --- | --- | --- |
| **func.exe version** | v4 | v5 |
| **Support level** | General availability (GA) | Preview |
| **Install footprint** | Full binary that includes all commands and capabilities for all native languages. | Small base install, plus workloads per-language and other features you add as needed. The host ships as its own workload, so you get the latest host version without re-downloading the CLI. |
| **Use when...** | You need full GA support for all development workflows. | You want a lightweight, workload-based experience with new features like quickstart templates and profiles that keep your local environment in sync with your Azure hosting plan configuration. |

Azure Functions Core Tools (v4 of func.exe) lets you develop and test your functions on your local computer. When you're ready, you can also use Core Tools to deploy your code project to Azure and work with application settings.

You're viewing the C# version of this article. Make sure to select your preferred Functions programming language at the top of the article.

If you want to get started right away, complete the [Core Tools quickstart article](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).
You're viewing the Java version of this article. Make sure to select your preferred Functions programming language at the top of the article.

If you want to get started right away, complete the [Core Tools quickstart article](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).
You're viewing the JavaScript version of this article. Make sure to select your preferred Functions programming language at the top of the article.

If you want to get started right away, complete the [Core Tools quickstart article](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).
You're viewing the PowerShell version of this article. Make sure to select your preferred Functions programming language at the top of the article.
 
If you want to get started right away, complete the [Core Tools quickstart article](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).
You're viewing the Python version of this article. Make sure to select your preferred Functions programming language at the top of the article.
 
If you want to get started right away, complete the [Core Tools quickstart article](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).
You're viewing the TypeScript version of this article. Make sure to select your preferred Functions programming language at the top of the article.
 
If you want to get started right away, complete the [Core Tools quickstart article](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).

## Sections (read in order)

1. [Install the Azure Functions Core Tools](<01_Install_the_Azure_Functions_Core_T.md>)
2. [Create your local project](<02_Create_your_local_project.md>)
3. [Create a function](<03_Create_a_function.md>)
4. [Add a binding to your function](<04_Add_a_binding_to_your_function.md>)
5. [Start the Functions runtime](<05_Start_the_Functions_runtime.md>)
6. [Run a local function](<06_Run_a_local_function.md>)
7. [Publish to Azure](<07_Publish_to_Azure.md>)
8. [Deploy project files](<08_Deploy_project_files.md>)
9. [Deploy containers](<09_Deploy_containers.md>)
10. [Work with app settings locally](<10_Work_with_app_settings_locally.md>)
11. [Configure binding extensions](<11_Configure_binding_extensions.md>)
12. [Core Tools versions](<12_Core_Tools_versions.md>)
