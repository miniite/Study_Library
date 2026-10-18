---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/extension_bundles/01_Overview_Define_an_extension_bundl"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions extension bundles - Overview + Define an extension bundle reference

[← overview](<_index.md>) · [Bundle versions →](<02_Bundle_versions.md>) · section 1/5 of [Azure Functions extension bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use extension bundles to make the correct set of Azure Functions trigger and binding extensions available in your non-.NET function code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles](https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Overview

Extension bundles add a predefined set of compatible binding extensions to your function app. A bundle contains all of the binding extensions currently supported by Functions. Extension bundles are versioned. Each version contains a specific set of binding extension versions that are verified to work together. 

You should always use the latest bundle version in your app, when possible.

When you create an Azure Functions project from a non-.NET template, extension bundles are already enabled in the app's `host.json` file.

You define an extension bundle reference in the `host.json` project file by adding an `extensionBundle` section, as in this example:

```json
{
    "version": "2.0",
    "extensionBundle": {
        "id": "Microsoft.Azure.Functions.ExtensionBundle",
        "version": "[4.0.0, 5.0.0)"
    }
}
```

In this example, the `version` value of `[4.0.0, 5.0.0)` instructs the Functions host to use a bundle version that is at least `4.0.0` but less than `5.0.0`, which includes all potential versions of 4.x. This notation effectively maintains your app on the latest available minor version of the v4.x extension bundle.

The following properties are available in `extensionBundle`:

| Property | Description |
| -------- | ----------- |
| `id` | The namespace for Azure Functions extension bundles. |
| `version` | The version range of the bundle to install. The Azure Functions runtime always chooses the maximum permissible version that the version range or interval defines. For example, a `version` value range of `[4.0.0, 5.0.0)` allows all bundle versions from 4.0.0 up to (but not including) 5.0.0. For more information, see the [interval notation for specifying version ranges](https://learn.microsoft.com/en-us/nuget/reference/package-versioning#version-ranges). |

> **Tip**
> You might also see the version range defined in your _host.json_ as `[4.*, 5.0.0)`, which is interpreted the same as `[4.0.0, 5.0.0)`.
