---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/03_Create_a_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Create a function

[← Create your local project](<02_Create_your_local_project.md>) · [Add a binding to your function →](<04_Add_a_binding_to_your_function.md>) · section 3/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a function to your project, run the `func new` command using the `--template` option to select your trigger template. The following example creates an HTTP trigger named *MyHttpTrigger*:

```console
func new --template "Http Trigger" --name MyHttpTrigger
```

This example creates a Queue Storage trigger named *MyQueueTrigger*:

```console
func new --template "Azure Queue Storage Trigger" --name MyQueueTrigger
```

The following considerations apply when adding functions:

+ When you run `func new` without the `--template` option, you're prompted to choose a template.

+ Use the [`func templates list`](<../../11_Reference/functions_core_tools_reference/22_func_settings_list.md#func-templates-list>) command to see the complete list of available templates for your language. 

+ When you add a trigger that connects to a service, you also need to add an application setting that references a connection string or a managed identity to the *local.settings.json* file. Using app settings in this way prevents you from having to embed credentials in your code. For more information, see [Work with app settings locally](#local-settings). 
+ Core Tools adds a reference to the specific binding extension to your C# project.

To learn more about the available options for the `func new` command, see the [`func new`](<../../11_Reference/functions_core_tools_reference/02_func_new.md#func-new>) reference.
