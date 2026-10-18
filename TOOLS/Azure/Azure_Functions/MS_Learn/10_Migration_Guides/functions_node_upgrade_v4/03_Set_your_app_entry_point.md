---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_node_upgrade_v4/03_Set_your_app_entry_point"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to version 4 of the Node.js programming model for Azure Functions - Set your app entry point

[← Requirements](<02_Requirements.md>) · [Define your function in code →](<04_Define_your_function_in_code.md>) · section 3/6 of [Migrate to version 4 of the Node.js programming model for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - This article shows you how to upgrade your existing function apps running on v3 of the Node.js programming model to v4.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-node-upgrade-v4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In v4 of the programming model, you can structure your code however you want. The only files that you need at the root of your app are *host.json* and *package.json*.

Otherwise, you define the file structure by setting the `main` field in your *package.json* file. You can set the `main` field to a single file or multiple files by using a [glob pattern](https://wikipedia.org/wiki/Glob_(programming)). The following table shows example values for the `main` field:

*[variant: programming-language-javascript]*

| Example | Description |
| --- | --- |
| **`src/index.js`** | Register functions from a single root file. |
| **`src/functions/*.js`** | Register each function from its own file. |
| **`src/{index.js,functions/*.js}`** | A combination where you register each function from its own file, but you still have a root file for general app-level code. |

*[variant: programming-language-typescript]*

| Example | Description |
| --- | --- |
| **`dist/src/index.js`** | Register functions from a single root file. |
| **`dist/src/functions/*.js`** | Register each function from its own file. |
| **`dist/src/{index.js,functions/*.js}`** | A combination where you register each function from its own file, but you still have a root file for general app-level code. |

> **Tip**
> Make sure you define a `main` field in your *package.json* file.

## Switch the order of arguments

The trigger input, instead of the invocation context, is now the first argument to your function handler. The invocation context, now the second argument, is simplified in v4 and isn't as required as the trigger input. You can leave it off if you aren't using it.

> **Tip**
> Switch the order of your arguments. For example, if you're using an HTTP trigger, switch `(context, request)` to either `(request, context)` or just `(request)` if you aren't using the context.
