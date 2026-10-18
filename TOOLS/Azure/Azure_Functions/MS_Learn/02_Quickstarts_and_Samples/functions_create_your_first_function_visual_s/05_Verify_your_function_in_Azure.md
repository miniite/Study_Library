---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/05_Verify_your_function_in_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create your first C# function in Azure using Visual Studio - Verify your function in Azure

[← Publish the project to Azure](<04_Publish_the_project_to_Azure.md>) · [Clean up resources →](<06_Clean_up_resources.md>) · section 5/6 of [Quickstart: Create your first C# function in Azure using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - In this quickstart, you learn how to use Visual Studio to create and publish a C# HTTP triggered function to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In the Azure portal, you should be in the **Overview** page for your new functions app. 

1. Under **Functions**, select your new function named **HttpExample**, then in the function page select **Get function URL** and then the **Copy to clipboard icon**. 

1. In the address bar in your browser, paste the URL you copied and run the request.

    The URL that calls your HTTP trigger function is in the following format:

    `https://<APP_NAME>.azurewebsites.net/api/HttpExample?name=Functions`

1. Go to this URL and you see a response in the browser to the remote GET request returned by the function, which looks like the following example:

    ![Function response in the browser](<../../_media/functions_create_your_first_function_vis_e7ff2e.png>)
