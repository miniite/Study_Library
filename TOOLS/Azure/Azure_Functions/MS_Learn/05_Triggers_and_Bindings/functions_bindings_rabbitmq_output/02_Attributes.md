---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_rabbitmq_output/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RabbitMQ output binding for Azure Functions overview - Attributes

[← Example](<01_Example.md>) · [Annotations →](<03_Annotations.md>) · section 2/5 of [RabbitMQ output binding for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn to send RabbitMQ messages from Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) and [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) C# libraries use an attribute to define an output binding that writes to a RabbitMQ queue.

**Extension v2.x+**

The `RabbitMQOutputAttribute` constructor accepts these parameters:

|Parameter | Description|
|---------|----------------------|
|**QueueName**| Name of the queue from which to receive messages. |
|**HostName**| This parameter is no longer supported and is ignored. It will be removed in a future version. |
|**ConnectionStringSetting**|The name of the app setting that contains the connection string for your RabbitMQ server. This setting only takes an app setting key name, you can't directly set a connection string value. For more information, see [Connections](#connections).|
|**UserNameSetting**| This parameter is no longer supported and is ignored. It will be removed in a future version. |
|**PasswordSetting**| This parameter is no longer supported and is ignored. It will be removed in a future version. |
|**Port**|Gets or sets the port used. Defaults to 0, which points to the RabbitMQ client's default port setting of `5672`. |
|**DisableCertificateValidation**|Gets or sets a value indicating whether certificate validation should be disabled. Not recommended for production. Does not apply when SSL is disabled.|

**Extension v2.x+**

The `RabbitMQAttribute` constructor accepts these parameters:

|Parameter | Description|
|---------|----------------------|
|**QueueName**| Name of the queue from which to receive messages. |
|**ConnectionStringSetting**|The name of the app setting that contains the connection string for your RabbitMQ server. This setting only takes an app setting key name, you can't directly set a connection string value. For more information, see [Connections](#connections).|
|**DisableCertificateValidation**|Gets or sets a value indicating whether certificate validation should be disabled. Not recommended for production. Does not apply when SSL is disabled.|

**Extension v1.x**

The `RabbitMQOutputAttribute` constructor accepts these parameters:

|Parameter | Description|
|---------|----------------------|
|**QueueName**| Name of the queue from which to receive messages. |
|**HostName**|Hostname of the queue, such as 10.26.45.210. Ignored when using `ConnectStringSetting`.|
|**UserNameSetting**|Name of the app setting that contains the username to access the queue, such as `UserNameSetting: "%< UserNameFromSettings >%"`. Ignored when using `ConnectStringSetting`.|
|**PasswordSetting**|Name of the app setting that contains the password to access the queue, such as `PasswordSetting: "%< PasswordFromSettings >%"`. Ignored when using `ConnectStringSetting`.|
|**ConnectionStringSetting**|The name of the app setting that contains the connection string for your RabbitMQ server. This setting only takes an app setting key name, you can't directly set a connection string value. For more information, see [Connections](#connections).|
|**Port**|Gets or sets the port used. Defaults to 0, which points to the RabbitMQ client's default port setting of `5672`. |

**Extension v1.x**

The `RabbitMQAttribute` constructor accepts these parameters:

|Parameter | Description|
|---------|----------------------|
|**QueueName**| Name of the queue from which to receive messages. |
|**HostName**|Hostname of the queue, such as 10.26.45.210. Ignored when using `ConnectStringSetting`.|
|**UserNameSetting**|Name of the app setting that contains the username to access the queue, such as `UserNameSetting: "%< UserNameFromSettings >%"`. Ignored when using `ConnectStringSetting`.|
|**PasswordSetting**|Name of the app setting that contains the password to access the queue, such as `PasswordSetting: "%< PasswordFromSettings >%"`. Ignored when using `ConnectStringSetting`.|
|**ConnectionStringSetting**|The name of the app setting that contains the connection string for your RabbitMQ server. This setting only takes an app setting key name, you can't directly set a connection string value. For more information, see [Connections](#connections).|
|**Port**|Gets or sets the port used. Defaults to 0, which points to the RabbitMQ client's default port setting of `5672`. |

---
