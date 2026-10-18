---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache_trigger_redislist/05_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redislist"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RedisListTrigger for Azure Functions - Configuration

[← Annotations](<04_Annotations.md>) · [Usage →](<06_Usage.md>) · section 5/6 of [RedisListTrigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use the RedisListTrigger Azure Functions for Azure Managed Redis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redislist](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redislist); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the function.json file.

| function.json Property | Description                                                                                                                                                 | Optional | Default |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|--------:|
| `type`                 | Name of the trigger.                                                                                                                                        | No       |         |
| `listPopFromBeginning` | Whether to delete the stream entries after the function has run. Set to `true`.                                                                             | Yes      | `true`  |
| `connection`     | The name of the [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) that contains the cache connection string, such as: `<cacheName>.redis.cache.windows.net:6380,password...` | No       |         |
| `key`                  | This field can be resolved using `INameResolver`.                                                                                                           | No       |         |
| `pollingIntervalInMs`  | How often to poll Redis in milliseconds.                                                                                                                    | Yes      | `1000`  |
| `messagesPerWorker`    | How many messages each functions instance should process. Used to determine how many instances the function should scale to.                                | Yes      | `100`   |
| `count`                | Number of entries to read from the cache at one time. Entries are processed in parallel.                                                                      | Yes      | `10`    |
| `name`                 | ?                                                                                                                                                           | Yes      |         |
| `direction`            | Set to `in`.                                                                                                                                                | No       |         |

See the Example section for complete examples.
