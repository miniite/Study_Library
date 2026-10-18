---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/04_Deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - Deployment

[← Running and debugging](<03_Running_and_debugging.md>) · [Triggers and bindings →](<05_Triggers_and_bindings.md>) · section 4/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section covers deployment strategies, CI/CD integration, and production best practices for Node.js Azure Functions.

#### Deployment methods

**1. Visual Studio Code deployment:**
- Install the [Azure Functions extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions).
- Right-click your function app in the Azure panel.
- Select **Deploy to Function App**.

**2. Azure Functions Core Tools:**
```bash
# Deploy to Azure
func azure functionapp publish <FunctionAppName>

# Deploy with custom settings
func azure functionapp publish <FunctionAppName> --build local --publish-local-settings
```

**3. Azure CLI deployment:**
```bash
# Deploy from local folder
az functionapp deployment source config-zip \
  --resource-group <ResourceGroupName> \
  --name <FunctionAppName> \
  --src <PathToZipFile>
```

#### Production configuration

**Application settings in Azure:**

Configure environment variables for production:
- `WEBSITE_NODE_DEFAULT_VERSION`: Set to `~18` or `~20`.
- `FUNCTIONS_WORKER_RUNTIME`: Set to `node`.
- Connection strings and API keys as secure app settings.
- `NODE_ENV`: Set to `production`.
