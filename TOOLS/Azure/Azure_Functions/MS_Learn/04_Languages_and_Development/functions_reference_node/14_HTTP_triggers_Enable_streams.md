---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/14_HTTP_triggers_Enable_streams"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - HTTP triggers - Enable streams

[← HTTP triggers - Prerequisites](<13_HTTP_triggers_Prerequisites.md>) · [HTTP triggers - Stream examples →](<15_HTTP_triggers_Stream_examples.md>) · section 14/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these steps to enable HTTP streams in your function app in Azure and in your local projects:

1. If you plan to stream large amounts of data, modify the [`FUNCTIONS_REQUEST_BODY_SIZE_LIMIT`](<../../11_Reference/functions_app_settings/_index.md>) setting in Azure. The default maximum body size allowed is `104857600`, which limits your requests to a size of about 100 MB.

1. For local development, also add `FUNCTIONS_REQUEST_BODY_SIZE_LIMIT` to the [local.settings.json file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>).

1. Add the following code to your app in any file included by your [main field](#programming-model).

   #### [JavaScript](#tab/javascript)

   ```javascript
   const { app } = require("@azure/functions");

   app.setup({ enableHttpStream: true });
   ```

   #### [TypeScript](#tab/typescript)

   ```typescript
   import { app } from "@azure/functions";

   app.setup({ enableHttpStream: true });
   ```

   ***
