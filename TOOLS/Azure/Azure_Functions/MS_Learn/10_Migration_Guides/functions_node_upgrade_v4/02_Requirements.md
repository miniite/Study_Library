---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_node_upgrade_v4/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to version 4 of the Node.js programming model for Azure Functions - Requirements

[← Considerations](<01_Considerations.md>) · [Set your app entry point →](<03_Set_your_app_entry_point.md>) · section 2/6 of [Migrate to version 4 of the Node.js programming model for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - This article shows you how to upgrade your existing function apps running on v3 of the Node.js programming model to v4.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Version 4 of the Node.js programming model requires the following minimum versions:

*[variant: programming-language-javascript]*
- [`@azure/functions`](https://www.npmjs.com/package/@azure/functions) npm package v4.0.0
- [Node.js](https://nodejs.org/en/about/previous-releases) v18+
- [Azure Functions Runtime](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>) v4.25+
- [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) v4.0.5382+ (if running locally)
*[variant: programming-language-typescript]*
- [`@azure/functions`](https://www.npmjs.com/package/@azure/functions) npm package v4.0.0
- [Node.js](https://nodejs.org/en/about/previous-releases) v18+
- [TypeScript](https://www.typescriptlang.org/) v4+
- [Azure Functions Runtime](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>) v4.25+
- [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) v4.0.5382+ (if running locally)

## Include the npm package

In v4, the [`@azure/functions`](https://www.npmjs.com/package/@azure/functions) npm package contains the primary source code that backs the Node.js programming model. In previous versions, that code shipped directly in Azure and the npm package had only the TypeScript types. You now need to include this package for both TypeScript and JavaScript apps. You _can_ include the package for existing v3 apps, but it isn't required.

> **Tip**
> Make sure the `@azure/functions` package is listed in the `dependencies` section (not `devDependencies`) of your *package.json* file. You can install v4 by using the following command: 
> ```
> npm install @azure/functions
> ```
