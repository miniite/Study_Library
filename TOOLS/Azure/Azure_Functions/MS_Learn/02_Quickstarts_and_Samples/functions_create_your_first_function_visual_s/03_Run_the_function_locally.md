---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/03_Run_the_function_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create your first C# function in Azure using Visual Studio - Run the function locally

[← Rename the function](<02_Rename_the_function.md>) · [Publish the project to Azure →](<04_Publish_the_project_to_Azure.md>) · section 3/6 of [Quickstart: Create your first C# function in Azure using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - In this quickstart, you learn how to use Visual Studio to create and publish a C# HTTP triggered function to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Visual Studio integrates with Azure Functions Core Tools so that you can test your functions locally using the full Azure Functions runtime.

1. To run your function, press <kbd>F5</kbd> in Visual Studio. You might need to enable a firewall exception so that the tools can handle HTTP requests. Authorization levels are never enforced when you run a function locally.

2. Copy the URL of your function from the Azure Functions runtime output.

    ![Azure local runtime](<../../_media/functions_debug_local_vs_03f383.png>)

3. Paste the URL for the HTTP request into your browser's address bar and run the request. The following image shows the response in the browser to the local GET request returned by the function: 

    ![Function localhost response in the browser](<../../_media/functions_run_browser_local_vs_1ffa1f.png>)

4. To stop debugging, press <kbd>Shift</kbd>+<kbd>F5</kbd> in Visual Studio.

After you've verified that the function runs correctly on your local computer, it's time to publish the project to Azure.
