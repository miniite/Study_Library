---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_rabbitmq_output/05_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RabbitMQ output binding for Azure Functions overview - Usage

[← Configuration](<04_Configuration.md>) · [overview ↑](<_index.md>) · section 5/5 of [RabbitMQ output binding for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn to send RabbitMQ messages from Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The parameter type supported by the RabbitMQ trigger depends on the Functions runtime version, the extension package version, and the C# modality used.

**Isolated worker model**

The RabbitMQ bindings currently support only string and serializable object types when running in an isolated worker process.

**In-process model**

Use the following parameter types for the output binding:

* `byte[]` - If the parameter value is null when the function exits, Functions doesn't create a message.
* `string` - If the parameter value is null when the function exits, Functions doesn't create a message.
* `POCO` - The message is formatted as a C# object.

When working with C# functions:

* Async functions need a return value or `IAsyncCollector` instead of an `out` parameter.

---

Use the following parameter types for the output binding:

* `byte[]` - If the parameter value is null when the function exits, Functions doesn't create a message.
* `string` - If the parameter value is null when the function exits, Functions doesn't create a message.
* `POJO` - If the parameter value isn't formatted as a Java object, an error will be received.
  
The queue message is available via `context.bindings.<NAME>` where `<NAME>` matches the name defined in function.json. If the payload is JSON, the value is deserialized into an object.

### Connections

> **Important**
> The RabbitMQ binding doesn't support Microsoft Entra authentication and managed identities. You can use Azure Key Vault to centrally managed your RabbitMQ connection strings. To learn more, see [Manage Connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections). 
>
> Starting with version 2.x of the extension, `hostName`, `userNameSetting`, and `passwordSetting` are no longer supported to define a connection to the RabbitMQ server. You must instead use `connectionStringSetting`.

The `connectionStringSetting` property can only accept the name of a key-value pair in app settings. You can't directly set a connection string value in the binding. 

For example, when you have set `connectionStringSetting` to `rabbitMQConnection` in your binding definition, your function app must have an app setting named `rabbitMQConnection` that returns either a connection value like `amqp://myuser:***@contoso.rabbitmq.example.com:5672` or an [Azure Key Vault reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/app-service-key-vault-references).

When running locally, you must also have the key value for `connectionStringSetting` defined in your *local.settings.json* file. Otherwise, your app can't connect to the service from your local computer and an error occurs.

## Related articles

- [Run a function when a RabbitMQ message is created (Trigger)](<../functions_bindings_rabbitmq_trigger/_index.md>)
