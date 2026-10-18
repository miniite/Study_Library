---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache_output/03_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Managed Redis output binding for Azure Functions - Attributes

[← Example](<02_Example.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [Azure Managed Redis output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use Redis output binding on an Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> All commands are supported for this binding.

The way in which you define an output binding parameter depends on whether your C# functions runs [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) or in an [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>).

The output binding is defined this way:

| Definition | Example | Description |
| ----- | ----- | ----- |
| On an `out` parameter | `[Redis(<Connection>, <Command>)] out string <Return_Variable>` | The string variable returned by the method is a key value that the binding uses to execute the command against the specific cache. |

In this case, the type returned by the method is a key value that the binding uses to execute the command against the specific cache.

When your function has multiple output bindings, you can instead apply the binding attribute to the property of a type that is a key value, which the binding uses to execute the command against the specific cache. For more information, see [Multiple output bindings](<../../04_Languages_and_Development/dotnet_isolated_process_guide/13_Bindings.md#multiple-output-bindings>).

---

Regardless of the C# process mode, the same properties are supported by the output binding attribute:

| Attribute property | Description  |
|--------------------| -------------|
| `Connection`  | The name of the [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) that contains the cache connection string, such as: `<cacheName>.redis.cache.windows.net:6380,password...` |
| `Command`  | The redis-cli command to be executed on the cache, such as:  `DEL`.  |

## Annotations

The `RedisOutput` annotation supports these properties:

| Property | Description                            |
|----------|---------------------------------------------------|
| `name` | The name of the specific input binding. |
| `connection`   | The name of the [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) that contains the cache connection string, such as: `<cacheName>.redis.cache.windows.net:6380,password...` |
| `command` | The redis-cli command to be executed on the cache, such as:  `DEL`. |

## Configuration

The following table explains the binding configuration properties that you set in the _function.json_ file.

| Property | Description                            |
|----------|---------------------------------------------------|
| `name` | The name of the specific input binding. |
| `connection`   | The name of the [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) that contains the cache connection string, such as: `<cacheName>.redis.cache.windows.net:6380,password...` |
| `command` | The redis-cli command to be executed on the cache, such as:  `DEL`. |

See the [Example section](#example) for complete examples.
