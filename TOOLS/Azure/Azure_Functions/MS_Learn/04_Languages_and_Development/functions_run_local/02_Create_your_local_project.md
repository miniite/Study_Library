---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/02_Create_your_local_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Create your local project

[← Install the Azure Functions Core Tools](<01_Install_the_Azure_Functions_Core_T.md>) · [Create a function →](<03_Create_a_function.md>) · section 2/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> For Python, you must run Core Tools commands in a virtual environment. For more information, see [Quickstart: Create a Python function in Azure from the command line](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).
In the terminal window or from a command prompt, run the following command to create a project in a new folder called *MyProjFolder*:

**Isolated worker model**

```console
func init MyProjFolder --worker-runtime dotnet-isolated 
```

By default, this command creates a project that runs in-process with the Functions host on the current [Long-Term Support (LTS) version of .NET Core]. You can use the `--target-framework` option to target a specific supported version of .NET, including .NET Framework. For more information, see the [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) reference.

**In-process model**

```console
func init MyProjFolder --worker-runtime dotnet 
```

This command creates a project that runs on the current [Long-Term Support (LTS) version of .NET Core]. For other .NET versions, create an app that runs in an isolated worker process from the Functions host. 

---

For a comparison between the two .NET process models, see [Differences between the isolated worker model and the in-process model](<../dotnet_isolated_in_process_differences/_index.md>).
Java uses a Maven archetype to create the local project, along with your first HTTP-triggered function. Rather than using `func init` and `func new`, you should instead follow the steps in the [Command line quickstart](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).  
### [v4](#tab/node-v4)
```console
func init MyProjFolder --worker-runtime javascript --model V4
```
### [v3](#tab/node-v3)
```console
func init MyProjFolder --worker-runtime javascript --model V3
```
---

This command creates a JavaScript project that uses the desired [programming model version](<../functions_reference_node/_index.md>).
### [v4](#tab/node-v4)
```console
func init MyProjFolder --worker-runtime typescript --model V4
```
### [v3](#tab/node-v3)
```console
func init MyProjFolder --worker-runtime typescript --model V3
```
---

This command creates a TypeScript project that uses the desired [programming model version](<../functions_reference_node/_index.md>).
### [v2](#tab/python-v2)
```console
func init MyProjFolder --worker-runtime python --model V2
```
### [v1](#tab/python-v1)
```console
func init MyProjFolder --worker-runtime python
```
---

This command creates a Python project that uses the desired [programming model version](<../functions_reference_python/_index.md>).

When you run `func init` without the `--worker-runtime` option, you're prompted to choose your project language. To learn more about the available options for the `func init` command, see the [`func init`](<../../11_Reference/functions_core_tools_reference/01_func_init.md#func-init>) reference.
