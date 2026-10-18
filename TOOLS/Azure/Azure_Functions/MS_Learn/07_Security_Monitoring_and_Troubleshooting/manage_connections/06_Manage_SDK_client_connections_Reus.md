---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/06_Manage_SDK_client_connections_Reus"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Manage SDK client connections - Reuse client instances

[← Manage SDK client connections](<05_Manage_SDK_client_connections.md>) · [Manage SDK client connections - Connection limits in a Consumption plan →](<07_Manage_SDK_client_connections_Conn.md>) · section 6/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these guidelines when using a service-specific client in an Azure Functions application:

- *Don't* create a new client with every function invocation.
- *Do* create a single, shared client that every function invocation can reuse.
- *Consider* creating a single, shared client in a helper class if different functions use the same service.

The recommended approach depends on your language:

**C#**

Use dependency injection to register singleton or scoped clients.

**Java**

Use `static final` fields for client instances.

**JavaScript**

Create clients at module scope, outside the function handler.

**PowerShell**

Initialize clients in `profile.ps1` using `$global:` variables.

**Python**

Create clients at module level, above the `FunctionApp()` instance.

**TypeScript**

Create clients at module scope, outside the function handler.

---

See [Client code examples](#client-code-examples) for complete patterns in each language.
