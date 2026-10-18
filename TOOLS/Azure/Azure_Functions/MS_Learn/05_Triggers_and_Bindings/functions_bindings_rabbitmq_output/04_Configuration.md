---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_rabbitmq_output/04_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RabbitMQ output binding for Azure Functions overview - Configuration

[← Annotations](<03_Annotations.md>) · [Usage →](<05_Usage.md>) · section 4/5 of [RabbitMQ output binding for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn to send RabbitMQ messages from Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the *function.json* file.

**Extension v2.x+**

|function.json property |Description|
|---------|----------------------|
|**type** | Must be set to `RabbitMQ`.|
|**direction** | Must be set to `out`. |
|**name** | The name of the variable that represents the queue in function code. |
|**queueName**| Name of the queue to send messages to. |
|**connectionStringSetting**|The name of the app setting that contains the connection string for your RabbitMQ server. This setting only takes an app setting key name, you can't directly set a connection string value. For more information, see [Connections](#connections).|
|**disableCertificateValidation**|Gets or sets a value indicating whether certificate validation should be disabled. Not recommended for production. Does not apply when SSL is disabled.|

**Extension v1.x**

|function.json property |Description|
|---------|----------------------|
|**type** | Must be set to `RabbitMQ`.|
|**direction** | Must be set to `out`. |
|**name** | The name of the variable that represents the queue in function code. |
|**queueName**| Name of the queue to send messages to. |
|**hostName**| Hostname of the queue, such as 10.26.45.210. Ignored when using `connectStringSetting`. |
|**userName**| Name of the app setting that contains the username to access the queue, such as UserNameSetting: "< UserNameFromSettings >". Ignored when using `connectStringSetting`.|
|**password**| Name of the app setting that contains the password to access the queue, such as UserNameSetting: "< UserNameFromSettings >". Ignored when using `connectStringSetting`.|
|**connectionStringSetting**|The name of the app setting that contains the connection string for your RabbitMQ server. This setting only takes an app setting key name, you can't directly set a connection string value. For more information, see [Connections](#connections).|
|**port**| Gets or sets the Port used. Defaults to 0, which points to the RabbitMQ client's default port setting of `5672`.|

---

When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.

See the [Example section](#example) for complete examples.
