---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/15_HTTP_triggers_Stream_examples"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - HTTP triggers - Stream examples

[← HTTP triggers - Enable streams](<14_HTTP_triggers_Enable_streams.md>) · [HTTP triggers - Stream considerations →](<16_HTTP_triggers_Stream_consideration.md>) · section 15/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows an HTTP triggered function that receives data through an HTTP POST request. The function streams this data to a specified output file:

**JavaScript**

**TypeScript**

---

The following example shows an HTTP triggered function that streams a file's content as the response to incoming HTTP GET requests:

**JavaScript**

**TypeScript**

---

For a ready-to-run sample app that uses streams, check out this [example on GitHub](https://github.com/Azure-Samples/azure-functions-nodejs-stream).
