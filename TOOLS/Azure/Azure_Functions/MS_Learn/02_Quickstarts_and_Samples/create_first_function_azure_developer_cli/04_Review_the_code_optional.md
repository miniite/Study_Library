---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/04_Review_the_code_optional"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a scalable web API using Azure Functions - Review the code (optional)

[← Run in your local environment](<03_Run_in_your_local_environment.md>) · [Deploy to Azure →](<05_Deploy_to_Azure.md>) · section 4/6 of [Quickstart: Build a scalable web API using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a scalable web API project to a Flex Consumption plan on Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-azure-developer-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can review the code that defines the two HTTP trigger function endpoints:
    
**`httpget`**

This `function.json` file defines the `httpget` function:
This `run.ps1` file implements the function code:
    
**`httppost`**
 

This `function.json` file defines the `httppost` function:
This `run.ps1` file implements the function code:

---

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd).
You can review the complete template project [here](https://github.com/Azure-Samples/azure-functions-java-flex-consumption-azd).
You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-javascript-azd).
You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-typescript-azd).
You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-powershell-azd).
You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-python-http-azd).
After you verify your functions locally, it's time to publish them to Azure.
