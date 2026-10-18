---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_node_upgrade_v4"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to version 4 of the Node.js programming model for Azure Functions

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4)

<!-- explainer:start -->
> **From Microsoft Learn** - This article shows you how to upgrade your existing function apps running on v3 of the Node.js programming model to v4.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article discusses the differences between version 3 and version 4 of the [Node.js programming model](<../../04_Languages_and_Development/functions_reference_node/_index.md>) and how to upgrade an existing v3 app. If you want to create a new v4 app instead of upgrading an existing v3 app, see the tutorial for either [Visual Studio Code (VS Code)](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>) or [Azure Functions Core Tools](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>). This article uses "tip" alerts to highlight the most important concrete actions that you should take to upgrade your app.
Version 4 is designed to provide Node.js developers with the following benefits:

- Provide a familiar and intuitive experience to Node.js developers.
- Make the file structure flexible with support for full customization.
- Switch to a code-centric approach for defining function configuration.

## Sections (read in order)

1. [Considerations](<01_Considerations.md>)
2. [Requirements](<02_Requirements.md>)
3. [Set your app entry point](<03_Set_your_app_entry_point.md>)
4. [Define your function in code](<04_Define_your_function_in_code.md>)
5. [Review your usage of context](<05_Review_your_usage_of_context.md>)
6. [Review your usage of HTTP types](<06_Review_your_usage_of_HTTP_types.md>)
