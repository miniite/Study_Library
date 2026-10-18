---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/07_Connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Hubs trigger for Azure Functions - Connections

[← Event metadata](<06_Event_metadata.md>) · [overview ↑](<_index.md>) · section 7/7 of [Azure Event Hubs trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn to use Azure Event Hubs trigger in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `connection` property is set to a key in application settings that returns a value used by the Functions runtime to connect to the Event Hubs namespace that contains the event hub used by the extension. The value of the connection property setting depends on the type of connection: 

+ **Managed identity connection**: The `connection` property is a `<CONNECTION_NAME_PREFIX>` shared by a group of settings that together define an identity-based connection to the namespace. For more information, see [Define identity connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections).
+ **[Key Vault reference](https://learn.microsoft.com/en-us/azure/key-vault/general/overview)**: The `connection` property setting returns an Azure Key Vault reference to the location where the connection string is centrally maintained. For more information, see [Define Key Vault connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections).
+ **[App Configuration reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-app-configuration/quickstart-azure-functions-csharp)**: The `connection` property setting returns an Azure App Configuration reference that returns a connection string or a Key Vault reference. For more information, see [Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#azure-app-configuration) in the connections article. 
+ **Connection string**: The `connection` property setting returns the actual connection string of the namespace. The connection string must be for an Event Hubs namespace, not the event hub itself. Because the connection string contains shared secret keys, you should consider using a managed identity connection, when possible. For more information, see [Define connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections).

To learn more about bindings connections, see [Manage connection in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections). 

To learn how to obtain the connection string for your Event Hubs namespace, see [Get an Event Hubs connection string](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-get-connection-string).

## host.json settings

The [host.json](<../../11_Reference/functions_host_json/04_customHandler.md#eventhub>) file contains settings that control Event Hubs trigger behavior. See the [host.json settings](<../functions_bindings_event_hubs/05_host_json_settings.md#hostjson-settings>) section for details regarding available settings.

## Next steps

- [Write events to an event stream (Output binding)](<../functions_bindings_event_hubs_output/_index.md>)
