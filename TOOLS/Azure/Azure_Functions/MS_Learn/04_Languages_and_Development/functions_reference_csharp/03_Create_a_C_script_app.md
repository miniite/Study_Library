---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_csharp/03_Create_a_C_script_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions legacy C# script (.csx) developer reference - Create a C# script app

[← Folder structure](<02_Folder_structure.md>) · [Binding to arguments →](<04_Binding_to_arguments.md>) · section 3/48 of [Azure Functions legacy C# script (.csx) developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/48)** - Understand how to develop Azure Functions using C# script.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are currently two ways to create a C# script app:

**Core Tools**

Create a C# script project by passing the `--csx` option when running the [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) command. You must also set `--worker-runtime` to `dotnet`, as in this example:

```command
func init --worker-runtime dotnet --csx
```

When working with a C# script app, you must supply the `--csx` option for other Core Tools where it's supported.

When deploying your C# script project to a function app in Azure, you can only deploy it to an app that uses the [in-process model for C#](<../functions_dotnet_class_library/_index.md>).

**Azure portal**

Create a C# script project by creating an app that uses a currently supported in-process .NET **version**, such as **8 (LTS), in-process model**. Don't select the Flex Consumption plan, which doesn't support the in-process model.

On the main page for your new app in the portal, select **Create function** under **Create in Azure portal**. This creates a C# script project, which you can code and test directly in the portal.

---

Keep these considerations in mind before creating a C# script app:

+ C# script is supported primarily to provide a convenient in-portal experience to help you quickly get started creating and running C# functions. For production-quality apps, you should instead develop your C# functions locally as a [compiled C# class library project](<../dotnet_isolated_process_guide/_index.md>).
+ C# script is only supported when running [in-process with the Functions host](<../functions_dotnet_class_library/_index.md>), which is a [legacy execution mode for C#](https://aka.ms/azure-functions-retirements/in-process-model).
+  You can't host C# script apps in the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), which is the recommended plan for dynamic scale apps. This is because the Flex Consumption plan only supports C# apps that use the [isolated worker model](<../dotnet_isolated_process_guide/_index.md>).
