---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_vs_code/11_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy function code to Azure using Visual Studio Code - Troubleshooting

[← Compile the custom handler for Azure](<10_Compile_the_custom_handler_for_Azu.md>) · [Next steps →](<12_Next_steps.md>) · section 11/12 of [Quickstart: Create and deploy function code to Azure using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Learn how to create a function, then publish the local code project to serverless hosting in Azure Functions using the Azure Functions extension in Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following table to resolve the most common issues encountered when using this article.

|Problem|Solution|
|--|--|
|Can't create a local function project?|Make sure you have the [Azure Functions extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) installed.|
|Can't run the function locally?|Make sure you have the latest version of [Azure Functions Core Tools installed](<../../04_Languages_and_Development/functions_run_local/_index.md>). <br/>When running on Windows, make sure that the default terminal shell for Visual Studio Code isn't set to WSL Bash.|
|Can't deploy function to Azure?|Review the Output for error information. The bell icon in the lower right corner is another way to view the output. Did you publish to an existing function app? That action overwrites the content of that app in Azure.|
|Couldn't run the cloud-based Function app?|Remember to use the query string to send in parameters, or use the request body for custom handlers.|

## Clean up resources

When you continue to the [next step](#next-steps) and add an Azure Storage queue binding to your function, you'll need to keep all your resources in place to build on what you've already done.

Otherwise, you can use the following steps to delete the function app and its related resources to avoid incurring any further costs.

1. In Visual Studio Code, select the Azure icon to open the Azure explorer. 
1. In the Resource Groups section, find your resource group.
1. Right-click the resource group and select **Delete**.

To learn more about Functions costs, see [Estimating Consumption plan costs](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-consumption-costs).
