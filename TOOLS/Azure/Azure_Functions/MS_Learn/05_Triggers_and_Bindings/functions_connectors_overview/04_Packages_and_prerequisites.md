---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_connectors_overview/04_Packages_and_prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use managed connectors in Azure Functions - Packages and prerequisites

[← Relationship to other Azure integration options](<03_Relationship_to_other_Azure_integr.md>) · [Connector-based triggers →](<05_Connector_based_triggers.md>) · section 4/8 of [Use managed connectors in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how Azure Functions integrates with Azure Connector Namespace so that you can create managed connectors to interact with services like Office 365, Teams, and SharePoint and respond to events in these services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-connectors-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each supported language has a small set of packages that bring in the trigger binding and the connector SDK clients.

The worker extension package ships the connector trigger binding. The `Azure.Connectors.Sdk.*` packages (one per connector) ship typed payloads and SDK clients.

```bash
dotnet add package Microsoft.Azure.Functions.Worker.Extensions.Connector --prerelease
dotnet add package Azure.Connectors.Sdk --prerelease
```

For the .NET isolated worker, target `net8.0` or `net10.0` and the latest Functions worker.

Python uses the preview extension bundle to load the trigger binding and the `azurefunctions-extensions-connectors` package for typed Office 365 models. Add the bundle to `host.json`:

```json
{
    "version": "2.0",
    "extensionBundle": {
        "id": "Microsoft.Azure.Functions.ExtensionBundle.Preview",
        "version": "[4.42.0, 5.0.0)"
    }
}
```

Install the runtime and extension packages:

```bash
pip install "azure-functions>=2.2.0b4"
pip install azurefunctions-extensions-connectors
```

The `@app.connector_trigger` decorator works for all managed connector types. Typed payload models are being actively developed and added through the `azurefunctions-extensions-connectors` package. For managed connectors without typed models, treat the payload as a string.

Node.js uses the experimental extension bundle to load the trigger binding. Add the bundle to `host.json`:

```json
{
    "version": "2.0",
    "extensionBundle": {
        "id": "Microsoft.Azure.Functions.ExtensionBundle.Preview",
        "version": "[4.42.0, 5.0.0)"
    }
}
```

Install the Functions library and the connector packages:

```bash
npm install @azure/functions
npm install @azure/functions-extensions-connectors
npm install @azure/connectors
```

Use the typed entry points in `@azure/functions-extensions-connectors` (for example, `connectors.office365.onNewEmail`) when typed models exist. Use `app.connectorTrigger` from `@azure/functions` for any managed connector when you want the raw payload.

> **Important**
> Go, Java, and PowerShell aren't supported in the public preview. See [Preview availability](#preview-availability) for the current list of supported runtimes.
