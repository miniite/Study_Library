---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_process_guide/01_Benefits_of_the_isolated_worker_mo"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guide for running C# Azure Functions in the isolated worker model - Benefits of the isolated worker model

[← overview](<_index.md>) · [Supported versions →](<02_Supported_versions.md>) · section 1/20 of [Guide for running C# Azure Functions in the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/20)** - Learn how to use the .NET isolated worker model to run your C# functions in Azure, which lets you run your functions on currently supported versions of .NET and .NET Framework.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can run your .NET class library functions in two modes: either [in the same process](<../functions_dotnet_class_library/_index.md>) as the Functions host runtime (_in-process_) or in an isolated worker process. When your .NET functions run in an isolated worker process, you can take advantage of the following benefits: 

+ **Fewer conflicts:** Because your functions run in a separate process, assemblies used in your app don't conflict with different versions of the same assemblies used by the host process. 
+ **Full control of the process**: You control the start-up of the app, which means that you can manage the configurations used and the middleware started.
+ **Standard dependency injection:** Because you have full control of the process, you can use current .NET behaviors for dependency injection and incorporating middleware into your function app.
+ **.NET version flexibility:** Running outside of the host process means that your functions can run on versions of .NET not natively supported by the Functions runtime, including the .NET Framework.  
 
If you have an existing C# function app that runs in-process, you need to migrate your app to take advantage of these benefits. For more information, see [Migrate .NET apps from the in-process model to the isolated worker model][migrate].

For a comprehensive comparison between the two modes, see [Differences between in-process and isolate worker process .NET Azure Functions](<../dotnet_isolated_in_process_differences/_index.md>).
