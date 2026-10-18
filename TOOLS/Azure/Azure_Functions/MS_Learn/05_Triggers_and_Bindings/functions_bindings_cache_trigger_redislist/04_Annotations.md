---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache_trigger_redislist/04_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redislist"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RedisListTrigger for Azure Functions - Annotations

[← Attributes](<03_Attributes.md>) · [Configuration →](<05_Configuration.md>) · section 4/6 of [RedisListTrigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use the RedisListTrigger Azure Functions for Azure Managed Redis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redislist](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redislist); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Parameter                 | Description                                                                                                                                                 | Required | Default |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------:|--------:|
| `name`                    | "entry"                                                                                                                                                     |          |         |
| `connection` | The name of the [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) that contains the cache connection string, such as: `<cacheName>.redis.cache.windows.net:6380,password...`| Yes      |         |
| `key`                     | This field can be resolved using INameResolver.                                                                                                             | Yes      |         |
| `pollingIntervalInMs`     | How often to poll Redis in milliseconds.                                                                                                                    | Optional | `1000`  |
| `messagesPerWorker`       | How many messages each functions instance should process. Used to determine how many instances the function should scale to.                                | Optional | `100`   |
| `count`                   | Number of entries to read from Redis at one time. These are processed in parallel.                                                                          | Optional | `10`    |
| `listPopFromBeginning`    | Whether to delete the stream entries after the function has run.                                                                                            | Yes      | `true`  |
