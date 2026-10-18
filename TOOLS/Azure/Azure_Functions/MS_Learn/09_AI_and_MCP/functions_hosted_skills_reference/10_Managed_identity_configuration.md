---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_reference/10_Managed_identity_configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills reference - Managed identity configuration

[← Model provider configuration](<09_Model_provider_configuration.md>) · [Built-in endpoints →](<11_Built_in_endpoints.md>) · section 10/11 of [Azure Functions hosted skills reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Reference for agent file fields, app configuration, MCP servers, skills, tools, model providers, managed identity, and built-in endpoints in Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The runtime uses managed identities when connecting to Azure resources that support Microsoft Entra authentication. Use `AZURE_CLIENT_ID` as the app's default identity selector, or use feature-specific settings for finer control:

| Runtime feature | Identity setting | Fallback<sup>1</sup> |
| --- | --- | --- |
| Azure OpenAI model provider<sup>2</sup> | `AZURE_CLIENT_ID` | `DefaultAzureCredential` |
| Azure AI Foundry model provider | `AZURE_CLIENT_ID` | `DefaultAzureCredential` |
| Azure Container Apps dynamic sessions sandbox | `system_tools.dynamic_sessions_code_interpreter.client_id` | `AZURE_CLIENT_ID`, then `DefaultAzureCredential` |
| MCP servers hosted in connector namespaces | The `auth.client_id` value in the server entry in `mcp.json` | `AZURE_CLIENT_ID`, then `DefaultAzureCredential` |
| Blob-backed session history<sup>3</sup> | `AzureWebJobsStorage__clientId` | `AZURE_CLIENT_ID`, then `DefaultAzureCredential` |

1. When you don't configure an identity setting, the runtime uses [DefaultAzureCredential](https://learn.microsoft.com/en-us/python/api/azure-identity/azure.identity.defaultazurecredential), which resolves to the system-assigned managed identity in Azure and your developer identity (Azure CLI or Visual Studio) locally.
1. When you configure an API key in Azure OpenAI (using `AZURE_OPENAI_API_KEY`), the model provider uses the key instead of a managed identity. For more information about SDK authentication with API keys or Microsoft Entra ID, see [Azure OpenAI v1 API authentication](https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle#code-changes).
1. Session history uses the same default host storage identity configuration as the Azure Functions host. Use `AzureWebJobsStorage`, `AzureWebJobsStorage__blobServiceUri`, and `AzureWebJobsStorage__clientId` to configure identity-based storage for blob-backed history. The runtime doesn't use a separate agent-specific identity setting for session history. For more information, see [Define connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>) in the Functions developer guide.
