---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/23_Configure_function_entry_point"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - Configure function entry point

[← ECMAScript modules (preview)](<22_ECMAScript_modules_preview.md>) · [Recommendations →](<24_Recommendations.md>) · section 23/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 23/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `function.json` properties `scriptFile` and `entryPoint` to set the location and name of your exported function. When you use TypeScript, you need the `scriptFile` property and it should point to the compiled JavaScript.

### Using `scriptFile`

By default, a JavaScript function runs from `index.js`. This file shares the same parent directory as the corresponding `function.json` file.

Use `scriptFile` to organize your folder structure. The following example shows one way to set up your folders:

```text
<project_root>/
 | - node_modules/
 | - myFirstFunction/
 | | - function.json
 | - lib/
 | | - sayHello.js
 | - host.json
 | - package.json
```

The `function.json` file for `myFirstFunction` should include a `scriptFile` property that points to the file with the exported function to run.

```json
{
  "scriptFile": "../lib/sayHello.js",
  "bindings": [
    ...
  ]
}
```

### Using `entryPoint`

In the v3 model, you must export a function by using `module.exports` so the function can be found and run. By default, the function that runs when triggered is the only export from that file. It can also be the export named `run` or the export named `index`. The following example sets `entryPoint` in `function.json` to a custom value, "logHello":

```json
{
  "entryPoint": "logHello",
  "bindings": [
    ...
  ]
}
```

**JavaScript**

```javascript
async function logHello(context) {
  context.log("Hello, world!");
}

module.exports = { logHello };
```

**TypeScript**

```typescript
import { AzureFunction, Context } from "@azure/functions";

const logHello: AzureFunction = async function (
  context: Context
): Promise<void> {
  context.log("Hello, world!");
};

export default { logHello };
```

---

<a name="considerations-for-javascript-functions"></a>
