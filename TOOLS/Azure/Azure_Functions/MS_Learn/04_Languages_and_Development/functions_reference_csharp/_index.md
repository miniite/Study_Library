---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_csharp"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions legacy C# script (.csx) developer reference

**Learn page, split into 48 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to develop Azure Functions using C# script.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article is an introduction to developing Azure Functions by using C# script (*.csx*).

> **Important**
> C# script apps run in the host process and are supported primarily to provide a convenient in-portal experience to help you quickly get started creating and running C# functions. For production-quality apps, you should instead develop your C# functions locally as a [compiled C# class library project that uses the isolated process model](<../dotnet_isolated_process_guide/_index.md>). To learn how to migrate a C# script project to a C# class library (isolated worker) project, see [Convert a C# script app to a C# project](#convert-a-c-script-app-to-a-c-project).

Azure Functions lets you develop functions using C# in one of the following ways:

| Type | Execution process | Code extension | Development environment | Reference |
| --- | ---- | --- | --- | --- | 
| C# script | in-process | .csx | [Portal](<../functions_create_function_app_portal/_index.md>)<br/>[Core Tools](<../functions_run_local/_index.md>) | [This article](#create-a-c-script-app) | 
| C# class library (isolated worker) | isolated worker process | .cs | [Visual Studio](<../functions_develop_vs/_index.md>)<br/>[Visual Studio Code](<../functions_develop_vs_code/_index.md>)<br />[Core Tools](<../functions_run_local/_index.md>) | [.NET isolated worker process functions](<../dotnet_isolated_process_guide/_index.md>) | 
| C# class library (in-process) | in-process | .cs | [Visual Studio](<../functions_develop_vs/_index.md>)<br/>[Visual Studio Code](<../functions_develop_vs_code/_index.md>)<br />[Core Tools](<../functions_run_local/_index.md>)| [In-process C# class library functions](<../functions_dotnet_class_library/_index.md>) |  

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

## Sections (read in order)

1. [How .csx works](<01_How_csx_works.md>)
2. [Folder structure](<02_Folder_structure.md>)
3. [Create a C# script app](<03_Create_a_C_script_app.md>)
4. [Binding to arguments](<04_Binding_to_arguments.md>)
5. [Supported types for bindings](<05_Supported_types_for_bindings.md>)
6. [Reusing .csx code](<06_Reusing_csx_code.md>)
7. [Binding to method return value](<07_Binding_to_method_return_value.md>)
8. [Logging](<08_Logging.md>)
9. [Cancellation tokens](<09_Cancellation_tokens.md>)
10. [Referencing external assemblies](<10_Referencing_external_assemblies.md>)
11. [Referencing custom assemblies](<11_Referencing_custom_assemblies.md>)
12. [Retry policies](<12_Retry_policies.md>)
13. [Binding at runtime](<13_Binding_at_runtime.md>)
14. [Convert a C# script app to a C# project](<14_Convert_a_C_script_app_to_a_C_proj.md>)
15. [Binding configuration and examples - Blob trigger](<15_Binding_configuration_and_examples.md>)
16. [Binding configuration and examples - Blob input](<16_Binding_configuration_and_examples.md>)
17. [Binding configuration and examples - Blob output](<17_Binding_configuration_and_examples.md>)
18. [Binding configuration and examples - RabbitMQ trigger](<18_Binding_configuration_and_examples.md>)
19. [Binding configuration and examples - Queue trigger](<19_Binding_configuration_and_examples.md>)
20. [Binding configuration and examples - Queue output](<20_Binding_configuration_and_examples.md>)
21. [Binding configuration and examples - Table input](<21_Binding_configuration_and_examples.md>)
22. [Binding configuration and examples - Table output](<22_Binding_configuration_and_examples.md>)
23. [Binding configuration and examples - Timer trigger](<23_Binding_configuration_and_examples.md>)
24. [Binding configuration and examples - HTTP trigger](<24_Binding_configuration_and_examples.md>)
25. [Binding configuration and examples - HTTP output](<25_Binding_configuration_and_examples.md>)
26. [Binding configuration and examples - Event Hubs trigger](<26_Binding_configuration_and_examples.md>)
27. [Binding configuration and examples - Event Hubs output](<27_Binding_configuration_and_examples.md>)
28. [Binding configuration and examples - Event Grid trigger](<28_Binding_configuration_and_examples.md>)
29. [Binding configuration and examples - Event Grid output](<29_Binding_configuration_and_examples.md>)
30. [Binding configuration and examples - Service Bus trigger](<30_Binding_configuration_and_examples.md>)
31. [Binding configuration and examples - Service Bus output](<31_Binding_configuration_and_examples.md>)
32. [Binding configuration and examples - Azure Cosmos DB v2 trigger](<32_Binding_configuration_and_examples.md>)
33. [Binding configuration and examples - Azure Cosmos DB v2 input](<33_Binding_configuration_and_examples.md>)
34. [Binding configuration and examples - Azure Cosmos DB v2 output](<34_Binding_configuration_and_examples.md>)
35. [Binding configuration and examples - Azure Cosmos DB v1 trigger](<35_Binding_configuration_and_examples.md>)
36. [Binding configuration and examples - Azure Cosmos DB v1 input](<36_Binding_configuration_and_examples.md>)
37. [Binding configuration and examples - Azure Cosmos DB v1 output](<37_Binding_configuration_and_examples.md>)
38. [Binding configuration and examples - Azure SQL trigger](<38_Binding_configuration_and_examples.md>)
39. [Binding configuration and examples - Azure SQL input](<39_Binding_configuration_and_examples.md>)
40. [Binding configuration and examples - Azure SQL output](<40_Binding_configuration_and_examples.md>)
41. [Binding configuration and examples - RabbitMQ output](<41_Binding_configuration_and_examples.md>)
42. [Binding configuration and examples - SendGrid output](<42_Binding_configuration_and_examples.md>)
43. [Binding configuration and examples - SignalR trigger](<43_Binding_configuration_and_examples.md>)
44. [Binding configuration and examples - SignalR input](<44_Binding_configuration_and_examples.md>)
45. [Binding configuration and examples - SignalR output](<45_Binding_configuration_and_examples.md>)
46. [Binding configuration and examples - Twilio output](<46_Binding_configuration_and_examples.md>)
47. [Binding configuration and examples - Warmup trigger](<47_Binding_configuration_and_examples.md>)
48. [Next steps](<48_Next_steps.md>)
