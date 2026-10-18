---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache_trigger_redisstream/05_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redisstream"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RedisStreamTrigger for Azure Functions - Configuration

[← Annotations](<04_Annotations.md>) · [Usage →](<06_Usage.md>) · section 5/6 of [RedisStreamTrigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use RedisStreamTrigger Azure Function for Azure Managed Redis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redisstream](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redisstream); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the function.json file.

| function.json Properties  | Description                                                                                                                                              | Required | Default |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|--------:|
| `type`                    |                                                                                                                                                          | Yes      |         |
| `deleteAfterProcess`      |                                                                                                                                                          | Optional | `false` |
| `connection` | The name of the [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) that contains the cache connection string, such as: `<cacheName>.redis.cache.windows.net:6380,password...` | Yes      |         |
| `key`                     | The key to read from.                                                                                                                                    | Yes      |         |
| `pollingIntervalInMs`     | How often to poll Redis in milliseconds.                                                                                                                 | Optional | `1000`  |
| `messagesPerWorker`       | (optional) The number of messages each functions worker should process. Used to determine how many workers the function should scale                     | Optional | `100`   |
| `count`                   | Number of entries to read from Redis at one time. These are processed in parallel.                                                                       | Optional | `10`    |
| `name`                    |                                                                                                                                                          | Yes      |         |
| `direction`               |                                                                                                                                                          | Yes      |         |

See the Example section for complete examples.
