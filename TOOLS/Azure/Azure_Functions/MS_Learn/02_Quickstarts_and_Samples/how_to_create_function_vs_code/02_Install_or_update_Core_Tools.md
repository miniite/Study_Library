---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_vs_code/02_Install_or_update_Core_Tools"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy function code to Azure using Visual Studio Code - Install or update Core Tools

[← Prerequisites](<01_Prerequisites.md>) · [Create your local project →](<03_Create_your_local_project.md>) · section 2/12 of [Quickstart: Create and deploy function code to Azure using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - Learn how to create a function, then publish the local code project to serverless hosting in Azure Functions using the Azure Functions extension in Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Functions extension for Visual Studio Code integrates with Azure Functions Core Tools so that you can run and debug your functions locally in Visual Studio Code by using the Azure Functions runtime. Before getting started, install Core Tools locally or update an existing installation to use the latest version.

> **Important**
> If you previously installed Core Tools on Windows by using the MSI installer, uninstall it from **Add or Remove Programs**. An existing MSI-based Core Tools installation might prevent Visual Studio Code from running and updating the correct version of Core Tools.

In Visual Studio Code, select **F1** to open the command palette, and then search for and run the command **Azure Functions: Install or Update Core Tools**.
    
This command tries to either start a package-based installation of the latest version of Core Tools or update an existing package-based installation. If you don't have npm or Homebrew installed on your local computer, [manually install or update Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local#install-the-azure-functions-core-tools).
