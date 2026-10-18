---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_node_upgrade_v4/01_Considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to version 4 of the Node.js programming model for Azure Functions - Considerations

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/6 of [Migrate to version 4 of the Node.js programming model for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - This article shows you how to upgrade your existing function apps running on v3 of the Node.js programming model to v4.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- The Node.js programming model shouldn't be confused with the Azure Functions runtime:
  - **Programming model**: Defines how you author your code and is specific to JavaScript and TypeScript.
  - **Runtime**: Defines underlying behavior of Azure Functions and is shared across all languages.
- The version of the programming model is strictly tied to the version of the [`@azure/functions`](https://www.npmjs.com/package/@azure/functions) npm package. It's versioned independently of the [runtime](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>). Both the runtime and the programming model use the number 4 as their latest major version, but that's a coincidence.
- You can't mix the v3 and v4 programming models in the same function app. As soon as you register one v4 function in your app, any v3 functions registered in *function.json* files are ignored.
