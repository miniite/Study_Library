---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_vs_code"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy function code to Azure using Visual Studio Code

**Learn page, split into 12 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a function, then publish the local code project to serverless hosting in Azure Functions using the Azure Functions extension in Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Visual Studio Code to create a function that responds to HTTP requests from a template. Use GitHub Copilot to improve the generated function code, verify code updates locally, and then deploy it to the serverless Flex Consumption hosting plan in Azure Functions.
Use Visual Studio Code to create a [custom handler](<../../04_Languages_and_Development/functions_custom_handlers/_index.md>) function that responds to HTTP requests. After verifying the code locally, you deploy it to the serverless Flex Consumption hosting plan in Azure Functions.

Custom handlers can be used to create functions in any language or runtime by running an HTTP server process. This article supports Rust.

> **Tip**
> **Looking for Go?** Go is now supported as a first-class language on Azure Functions. See the [Go quickstart](<../how_to_create_function_azure_cli/_index.md>) to get started.

Completing this quickstart incurs a small cost of a few USD cents or less in your Azure account.

Make sure to select your preferred development language at the top of the article.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Install or update Core Tools](<02_Install_or_update_Core_Tools.md>)
3. [Create your local project](<03_Create_your_local_project.md>)
4. [Create and build your function](<04_Create_and_build_your_function.md>)
5. [Configure your function app](<05_Configure_your_function_app.md>)
6. [Run the function locally](<06_Run_the_function_locally.md>)
7. [Use AI to normalize and validate input](<07_Use_AI_to_normalize_and_validate_i.md>)
8. [Sign in to Azure](<08_Sign_in_to_Azure.md>)
9. [Create the function app in Azure](<09_Create_the_function_app_in_Azure.md>)
10. [Compile the custom handler for Azure](<10_Compile_the_custom_handler_for_Azu.md>)
11. [Troubleshooting](<11_Troubleshooting.md>)
12. [Next steps](<12_Next_steps.md>)
