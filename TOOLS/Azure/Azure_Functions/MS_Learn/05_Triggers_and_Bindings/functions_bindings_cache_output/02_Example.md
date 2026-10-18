---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache_output/02_Example"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Managed Redis output binding for Azure Functions - Example

[← Scope of availability for functions bindings](<01_Scope_of_availability_for_function.md>) · [Attributes →](<03_Attributes.md>) · section 2/4 of [Azure Managed Redis output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use Redis output binding on an Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A C# function can be created by using one of the following C# modes:

* [Isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide): Compiled C# function that runs in a worker process that's isolated from the runtime. Isolated worker process is required to support C# functions running on LTS and non-LTS versions .NET and the .NET Framework. Extensions for isolated worker process functions use `Microsoft.Azure.Functions.Worker.Extensions.*` namespaces.
* [In-process model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library): Compiled C# function that runs in the same process as the Functions runtime. In a variation of this model, Functions can be run using [C# scripting](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-csharp), which is supported primarily for C# portal editing. Extensions for in-process functions use `Microsoft.Azure.WebJobs.Extensions.*` namespaces.

The following example shows a pub/sub trigger on the set event with an output binding to the same Redis instance. The set event triggers the cache and the output binding returns a delete command for the key that triggered the function.

> **Important**
>
>For .NET functions, using the _isolated worker_ model is recommended over the _in-process_ model. For a comparison of the _in-process_ and _isolated worker_ models, see differences between the _isolated worker_ model and the _in-process_ model for .NET on Azure Functions.

**Isolated process**

```c#

using Microsoft.Extensions.Logging;

namespace Microsoft.Azure.Functions.Worker.Extensions.Redis.Samples.RedisOutputBinding
{
    internal class SetDeleter
    {
        [Function(nameof(SetDeleter))]
        [RedisOutput(Common.connectionString, "DEL")]
        public static string Run(
            [RedisPubSubTrigger(Common.connectionString, "__keyevent@0__:set")] string key,
            ILogger logger)
        {
            logger.LogInformation($"Deleting recently SET key '{key}'");
            return key;
        }
    }
}
```

---

**In-process**

```csharp
using Microsoft.Extensions.Logging;

namespace Microsoft.Azure.WebJobs.Extensions.Redis.Samples.RedisOutputBinding
{
    internal class SetDeleter
    {
        [FunctionName(nameof(SetDeleter))]
        public static void Run(
            [RedisPubSubTrigger(Common.connectionStringSetting, "__keyevent@0__:set")] string key,
            [Redis(Common.connectionStringSetting, "DEL")] out string[] arguments,
            ILogger logger)
        {
            logger.LogInformation($"Deleting recently SET key '{key}'");
            arguments = new string[] { key };
        }
    }
}
```

---

The following example shows a pub/sub trigger on the set event with an output binding to the same Redis instance. The set event triggers the cache and the output binding returns a delete command for the key that triggered the function.

```java
package com.function.RedisOutputBinding;

import com.microsoft.azure.functions.*;
import com.microsoft.azure.functions.annotation.*;
import com.microsoft.azure.functions.redis.annotation.*;

public class SetDeleter {
    @FunctionName("SetDeleter")
    @RedisOutput(
                name = "value",
                connection = "redisConnectionString",
                command = "DEL")
    public String run(
            @RedisPubSubTrigger(
                name = "key",
                connection = "redisConnectionString",
                channel = "__keyevent@0__:set")
                String key,
            final ExecutionContext context) {
        context.getLogger().info("Deleting recently SET key '" + key + "'");
        return key;
    }
}

```

This example shows a pub/sub trigger on the set event with an output binding to the same Redis instance. The set event triggers the cache and the output binding returns a delete command for the key that triggered the function.

**Model v3**

The bindings are defined in the `function.json`` file:

```json
{
    "bindings": [
        {
            "type": "redisPubSubTrigger",
            "connection": "redisConnectionString",
            "channel": "__keyevent@0__:set",
            "name": "key",
            "direction": "in"
        },
        {
            "type": "redis",
            "connection": "redisConnectionString",
            "command": "DEL",
            "name": "$return",
            "direction": "out"
        }
    ],
    "scriptFile": "index.js"
}
```

This code from the `index.js` file takes the key from the trigger and returns it to the output binding to delete the cached item.

```javascript
module.exports = async function (context, key) {
    context.log("Deleting recently SET key '" + key + "'");
    return key;
}

```

**Model v4**

> **Important**
> The Node.js v4 model for Functions isn't yet supported by the Azure Cache for Redis extension. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).  

---
This example shows a pub/sub trigger on the set event with an output binding to the same Redis instance. The set event triggers the cache and the output binding returns a delete command for the key that triggered the function.

The bindings are defined in this `function.json` file:

```json
{
    "bindings": [
        {
            "type": "redisPubSubTrigger",
            "connection": "redisLocalhost",
            "channel": "__keyevent@0__:set",
            "name": "key",
            "direction": "in"
        },
        {
            "type": "redis",
            "connection": "redisLocalhost",
            "command": "DEL",
            "name": "retVal",
            "direction": "out"
        }
    ],
    "scriptFile": "run.ps1"
}

```

This code from the `run.ps1` file takes the key from the trigger and passes it to the output binding to delete the cached item.

```powershell
param($key, $TriggerMetadata)
Write-Host "Deleting recently SET key '$key'"
Push-OutputBinding -Name retVal -Value $key
```

This example shows a pub/sub trigger on the set event with an output binding to the same Redis instance. The set event triggers the cache and the output binding returns a delete command for the key that triggered the function.

**v1**

The bindings are defined in this `function.json` file:

```json
{
    "bindings": [
        {
            "type": "redisPubSubTrigger",
            "connection": "redisLocalhost",
            "channel": "__keyevent@0__:set",
            "name": "key",
            "direction": "in"
        },
        {
            "type": "redis",
            "connection": "redisLocalhost",
            "command": "DEL",
            "name": "$return",
            "direction": "out"
        }
    ],
    "scriptFile": "__init__.py"
}
```

This code from the `__init__.py` file takes the key from the trigger and passes it to the output binding to delete the cached item.

```python
import logging

def main(key: str) -> str:
    logging.info("Deleting recently SET key '" + key + "'")
    return key
```

**v2**

> **Important**
> The Node.js v4 model for Functions isn't yet supported by the Azure Cache for Redis extension. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).  

---
