---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_warmup/01_Install_extension_Example"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions warmup trigger - Install extension + Example

[← overview](<_index.md>) · [Usage →](<02_Usage.md>) · section 1/2 of [Azure Functions warmup trigger](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Understand how to use the warmup trigger in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-warmup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Install extension

You must install this [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Warmup) when your C# class library function app runs in the [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>). When your C# app [runs in-process with the host](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), you don't need to install an extra package. 

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Go support isn't currently available for this binding.

You can create a C# function by using one of the following C# modes:

* [Isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide): Compiled C# function that runs in a worker process that's isolated from the runtime. An isolated worker process is required to support C# functions running on long-term support (LTS) and non-LTS versions for .NET and the .NET Framework.
* [In-process model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library): Compiled C# function that runs in the same process as the Azure Functions runtime.
* [C# script](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-csharp): Used primarily when you create C# functions in the Azure portal.

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

**Isolated worker model**

The following example shows a [C# function](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) that runs on each new instance when added to your app. 

**In-process model**

The following example shows a [C# function](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) that runs on each new instance when added to your app. 

```cs
using Microsoft.Azure.WebJobs;
using Microsoft.Extensions.Logging;
 
namespace WarmupSample
{

    //Declare shared dependencies here

    public static class Warmup
    {
        [FunctionName("Warmup")]
        public static void Run([WarmupTrigger()] WarmupContext context,
            ILogger log)
        {
            //Initialize shared dependencies here
            
            log.LogInformation("Function App instance is warm.");
        }
    }
}
```

---

The following example shows a warmup trigger that runs when each new instance is added to your app.

```java
@FunctionName("Warmup")
public void warmup( @WarmupTrigger Object warmupContext, ExecutionContext context) {
    context.getLogger().info("Function App instance is warm.");
}
```

**Model v4**

The following example shows a [JavaScript function](<../../04_Languages_and_Development/functions_reference_node/_index.md>) with a warmup trigger that runs on each new instance when added to your app:

**Model v3**

The following example shows a warmup trigger in a *function.json* file and a [JavaScript function](<../../04_Languages_and_Development/functions_reference_node/_index.md>) that runs on each new instance when added to your app.

Here's the *function.json* file:

```json
{
    "bindings": [
        {
            "type": "warmupTrigger",
            "direction": "in",
            "name": "warmupContext"
        }
    ]
}
```

The [configuration](#configuration) section explains these properties.

Here's the JavaScript code:

```JavaScript
module.exports = async function (context, warmupContext) {
    context.log('Function App instance is warm.');
};
```

---

**Model v4**

The following example shows a [TypeScript function](<../../04_Languages_and_Development/functions_reference_node/_index.md>) with a warmup trigger that runs on each new instance when added to your app:

**Model v3**
TypeScript samples aren't documented for model v3.

---

Here's the *function.json* file:

```json
{
    "bindings": [
        {
            "type": "warmupTrigger",
            "direction": "in",
            "name": "warmupContext"
        }
    ]
}
```
PowerShell example code pending.

The following example shows a warmup trigger in a *function.json* file and a [Python function](<../../04_Languages_and_Development/functions_reference_python/_index.md>) that runs on each new instance when it'is added to your app.

Your function must be named `warmup` (case-insensitive) and there can only be one warmup function per app.
**v2**

```python
import logging
import azure.functions as func

app = func.FunctionApp()

@app.warm_up_trigger('warmup')
def warmup(warmup) -> None:
    logging.info('Function App instance is warm')
```

For more information, see [Configuration](#configuration).

**v1**
Here's the *function.json* file:

```json
{
    "bindings": [
        {
            "type": "warmupTrigger",
            "direction": "in",
            "name": "warmupContext"
        }
    ]
}
```

For more information, see [Configuration](#configuration).

Here's the Python code:

```python
import logging
import azure.functions as func

def main(warmupContext: func.Context) -> None:
    logging.info('Function App instance is warm.')
```

## Attributes

Both [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) and [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) C# libraries use the `WarmupTrigger` attribute to define the function. C# script instead uses a [function.json configuration file](#configuration).

**Isolated worker model**

Use the `WarmupTrigger` attribute to define the function. This attribute has no parameters.

**In-process model**

Use the `WarmupTrigger` attribute to define the function. This attribute has no parameters.   

---

## Annotations

Warmup triggers don't require annotations. Just use a name of `warmup` (case-insensitive) for the `FunctionName` annotation.

## Configuration

**Model v4**

- Your function-trigger must be named `warmupTrigger` (case-insensitive).
- There are no properties that need to be set on the `options` object passed to the `app.warmup()` method.

**Model v3**

The following table explains the binding configuration properties that you set in the *function.json* file. 

|function.json property |Description|
|---------|----------------------|
| **type** | Required - must be set to `warmupTrigger`. |
| **direction** | Required - must be set to `in`. |
| **name** | Required - the variable name used in function code. A `name` of `warmupContext` is recommended for the binding parameter.|

## Configuration

The following table explains the binding configuration properties that you set in the *function.json* file. 

|function.json property |Description|
|---------|----------------------|
| **type** | Required - must be set to `warmupTrigger`. |
| **direction** | Required - must be set to `in`. |
| **name** | Required - the variable name used in function code. A `name` of `warmupContext` is recommended for the binding parameter.|

See the [Example section](#example) for complete examples.
