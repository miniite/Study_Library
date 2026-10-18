---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_grid_output/07_Connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Grid output binding for Azure Functions - Connections

[← Usage](<06_Usage.md>) · [overview ↑](<_index.md>) · section 7/7 of [Azure Event Grid output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn to send an Event Grid event in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two ways of authenticating to an Event Grid topic when using the Event Grid output binding:

| Authentication method | Description |
| ----- | ----- |
| Using a topic key | Set the `TopicEndpointUri` and `TopicKeySetting` properties, as described in [Use a topic key](#use-a-topic-key). | 
| Using an identity | Set the `Connection` property to the name of a shared prefix for multiple application settings, together defining [identity-based authentication](#identity-based-authentication). This method is supported when using version 3.3.x or higher of the extension. | 

### Use a topic key

Use the following steps to configure a topic key:

1. Follow the steps in [Get access keys](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/get-access-keys) to obtain the topic key for your Event Grid topic.

1. In your application settings, create a setting that defines the topic key value. Use the name of this setting for the `TopicKeySetting` property of the binding.
 
1. In your application settings, create a setting that defines the topic endpoint. Use the name of this setting for the `TopicEndpointUri` property of the binding.

### Identity-based authentication

When using version 3.3.x or higher of the extension, you can connect to an Event Grid topic using a [Microsoft Entra identity](https://learn.microsoft.com/en-us/azure/azure-functions/../active-directory/fundamentals/active-directory-whatis) to avoid having to obtain and work with topic keys. 

You need to create an application setting that returns the topic endpoint URI. The name of the setting should combine a _unique common prefix_ (for example, `myawesometopic`) with the value `__topicEndpointUri`. Then, you must use that common prefix (in this case, `myawesometopic`) when you define the `Connection` property in the binding.

In this mode, the extension requires the following properties:

| Property           | Environment variable template                | Description         | Example value |
|--------------------|----------------------------------------------|---------------------|---------------|
| Topic Endpoint URI | `<CONNECTION_NAME_PREFIX>__topicEndpointUri` | The topic endpoint. | `https://<topic-name>.centralus-1.eventgrid.azure.net/api/events`  |

More properties can be used to customize the connection. See [Common properties for identity-based connections](<../../04_Languages_and_Development/functions_reference/04_Connect_to_services.md#common-properties-for-identity-based-connections>).

> **Note**
> When using [Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-app-configuration/quickstart-azure-functions-csharp) or [Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) to provide settings for managed identity-based connections, setting names should use a valid key separator such as `:` or `/` in place of the `__` to ensure names are resolved correctly.
> 
> For example, `<CONNECTION_NAME_PREFIX>:topicEndpointUri`.

When hosted in the Azure Functions service, identity-based connections use a [managed identity](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/overview-managed-identity). The system-assigned identity is used by default, although a user-assigned identity can be specified with the `credential` and `clientID` properties. Note that configuring a user-assigned identity with a resource ID is **not** supported. When run in other contexts, such as local development, your developer identity is used instead, although this can be customized. See [Local development with identity-based connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference#local-development-with-identity-based-connections).

#### Grant permission to the identity

Whatever identity is being used must have permissions to perform the intended actions. For most Azure services, this means you need to [assign a role in Azure RBAC](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/role-based-access-control/role-assignments-steps), using either built-in or custom roles which provide those permissions.

> **Important**
> Some permissions might be exposed by the target service that are not necessary for all contexts. Where possible, adhere to the **principle of least privilege**, granting the identity only required privileges. For example, if the app only needs to be able to read from a data source, use a role that only has permission to read. It would be inappropriate to assign a role that also allows writing to that service, as this would be excessive permission for a read operation. Similarly, you would want to ensure the role assignment is scoped only over the resources that need to be read.

You must create a role assignment that provides access to your Event Grid topic at runtime. Management roles like [Owner](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/role-based-access-control/built-in-roles#owner) are not sufficient. The following table shows built-in roles that are recommended when using the Event Hubs extension in normal operation. Your application may require additional permissions based on the code you write.

| Binding type   | Example built-in roles                                          |
|----------------|-----------------------------------------------------------------|
| Output binding | [EventGrid Contributor](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/role-based-access-control/built-in-roles#eventgrid-contributor), [EventGrid Data Sender](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/role-based-access-control/built-in-roles#eventgrid-data-sender)  |

## Next steps

* [Dispatch an Event Grid event](<../functions_bindings_event_grid_trigger/_index.md>)

[EventGridEvent2]: /dotnet/api/azure.messaging.eventgrid.eventgridevent
[EventGridEvent]: /dotnet/api/microsoft.azure.eventgrid.models.eventgridevent
[CloudEvent]: /dotnet/api/azure.messaging.cloudevent
[String]: /dotnet/api/system.string
[JObject]: https://www.newtonsoft.com/json/help/html/t_newtonsoft_json_linq_jobject.htm
