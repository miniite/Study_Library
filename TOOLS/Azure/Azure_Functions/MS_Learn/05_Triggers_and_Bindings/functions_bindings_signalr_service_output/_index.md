---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_signalr_service_output"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SignalR Service output binding for Azure Functions

**Learn page, split into 7 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-output)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the SignalR Service output binding for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-signalr-service-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the *SignalR* output binding to send one or more messages using Azure SignalR Service. You can broadcast a message to:

- All connected clients
- Connected clients in a specified group
- Connected clients authenticated to a specific user

The output binding also allows you to manage groups, such as adding a client or user to a group, removing a client or user from a group.

For information on setup and configuration details, see the [overview](<../functions_bindings_signalr_service/_index.md>).

## Sections (read in order)

1. [Example - Broadcast to all clients](<01_Example_Broadcast_to_all_clients.md>)
2. [Example - Send to a user](<02_Example_Send_to_a_user.md>)
3. [Example - Send to a group](<03_Example_Send_to_a_group.md>)
4. [Example - Group management](<04_Example_Group_management.md>)
5. [Attributes](<05_Attributes.md>)
6. [Configuration](<06_Configuration.md>)
7. [Usage](<07_Usage.md>)
