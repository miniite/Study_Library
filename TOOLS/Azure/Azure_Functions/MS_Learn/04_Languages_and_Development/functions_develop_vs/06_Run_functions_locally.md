---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs/06_Run_functions_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions using Visual Studio - Run functions locally

[← Add bindings](<05_Add_bindings.md>) · [Publish to Azure →](<07_Publish_to_Azure.md>) · section 6/11 of [Develop Azure Functions using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Find out how to use Azure Functions Tools for Visual Studio 2022 to develop and test C# class library function apps and publish them to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use Azure Functions Core Tools to run Functions projects on your local development computer. When you select **F5** to debug a Functions project, the local Functions host (`func.exe`) starts to listen on a local port (usually 7071). Any callable function endpoints are written to the output, and you can use these endpoints for testing your functions. For more information, see [Develop Azure Functions locally using Core Tools](<../functions_run_local/_index.md>). You're prompted to install these tools the first time you start a function from Visual Studio.

> **Important**
> Starting with version 4.0.6517 of the Core Tools, in-process model projects must reference [version 4.5.0 or later of `Microsoft.NET.Sdk.Functions`](https://www.nuget.org/packages/Microsoft.NET.Sdk.Functions/4.5.0). If you use an earlier version, the `func start` command generates an error.

To start your function in Visual Studio in debug mode, take the following steps:

1. Select **F5**. If prompted, accept the request from Visual Studio to download and install Azure Functions Core Tools. You might also need to turn on a firewall exception so that the tools can handle HTTP requests.

1. When the project runs, test your code the same way you test a deployed function. 

   When you run Visual Studio in debug mode, breakpoints are hit as expected.

For a more detailed testing scenario that uses Visual Studio, see [Test functions](#test-functions), later in this article.
