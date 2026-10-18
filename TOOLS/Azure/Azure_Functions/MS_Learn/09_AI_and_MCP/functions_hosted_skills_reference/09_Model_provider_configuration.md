---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_reference/09_Model_provider_configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills reference - Model provider configuration

[← Custom Python tools](<08_Custom_Python_tools.md>) · [Managed identity configuration →](<10_Managed_identity_configuration.md>) · section 9/11 of [Azure Functions hosted skills reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Reference for agent file fields, app configuration, MCP servers, skills, tools, model providers, managed identity, and built-in endpoints in Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The runtime supports these model providers, including Azure OpenAI, Azure AI Foundry, and OpenAI.

### Provider selection

You must configure at least one provider signal for the runtime to create a chat client. You can explicitly set the provider by using the `AZURE_FUNCTIONS_AGENTS_PROVIDER` setting or let the runtime infer the provider from your other app settings.

Use these provider settings:

| Provider | `AZURE_FUNCTIONS_AGENTS_PROVIDER` value | Required settings | Optional settings | Model setting behavior |
| --- | --- | --- | --- | --- |
| Azure AI Foundry | `foundry` | `FOUNDRY_PROJECT_ENDPOINT` | `AZURE_CLIENT_ID` when you want a user-assigned managed identity | Set `FOUNDRY_MODEL` to the model deployment name that the Foundry project should use. |
| Azure OpenAI | `azure_openai` | `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT` | `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_API_VERSION`, `AZURE_CLIENT_ID` when you want a user-assigned managed identity | Set `AZURE_OPENAI_DEPLOYMENT` to the Azure OpenAI deployment name. |
| OpenAI | `openai` | `OPENAI_API_KEY` | None | Set `AZURE_FUNCTIONS_AGENTS_MODEL` to the OpenAI model name when you don't pass a model in agent or runtime configuration. |

When you don't set `AZURE_FUNCTIONS_AGENTS_PROVIDER`, the runtime auto-detects the provider in this order:

1. `AZURE_OPENAI_ENDPOINT` selects Azure OpenAI.
1. `FOUNDRY_PROJECT_ENDPOINT` selects Azure AI Foundry.
1. `OPENAI_API_KEY` selects OpenAI.

When you rely on auto-detection, the provider-specific setting that identified the provider still needs to be accompanied by the provider's required model setting. For example, `FOUNDRY_PROJECT_ENDPOINT` still needs `FOUNDRY_MODEL`, and `AZURE_OPENAI_ENDPOINT` still needs `AZURE_OPENAI_DEPLOYMENT`.

`AZURE_FUNCTIONS_AGENTS_MODEL` is a runtime-wide fallback model setting. Its valid values depend on the active provider:

+ For Azure AI Foundry, use a model deployment name that exists in the Foundry project, such as `gpt-5.4`.
+ For Azure OpenAI, use the deployment name only if you intentionally want the runtime-wide fallback. In most apps, set `AZURE_OPENAI_DEPLOYMENT` instead.
+ For OpenAI, use the model name accepted by the OpenAI API, such as `gpt-4o-mini`.

### Model precedence

Model selection follows this general precedence order:

1. The model requested by the agent or runtime call.
1. Provider-specific settings, such as `AZURE_OPENAI_DEPLOYMENT` or `FOUNDRY_MODEL`.
1. The model set in `AZURE_FUNCTIONS_AGENTS_MODEL`.
1. The active provider's built-in default model.
