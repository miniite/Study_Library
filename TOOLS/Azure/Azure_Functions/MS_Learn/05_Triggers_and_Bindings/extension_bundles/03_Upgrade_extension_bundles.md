---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/extension_bundles/03_Upgrade_extension_bundles"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions extension bundles - Upgrade extension bundles

[← Bundle versions](<02_Bundle_versions.md>) · [Extension bundles support policy →](<04_Extension_bundles_support_policy.md>) · section 3/5 of [Azure Functions extension bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use extension bundles to make the correct set of Azure Functions trigger and binding extensions available in your non-.NET function code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles](https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

It's important to keep your bundle version up-to-date so that your apps can continue to be eligible for new features, security patches, and performance optimizations. 

To upgrade your app to the most recent bundle, edit the host.json file in the root of your app project. Set the value of `extensionBundle.version` to `[4.0.0,5.0.0)`, which should look like this in your host.json file:

```json
{
    "version": "2.0",
    "extensionBundle": {
        "id": "Microsoft.Azure.Functions.ExtensionBundle",
        "version": "[4.0.0, 5.0.0)"
    }
}
```

Keep these considerations in mind when upgrading the extension bundle version used by your app:

+ The contents of the latest 4.x bundle can always be found at [this release page in the repo](https://github.com/Azure/azure-functions-extension-bundles/releases/latest).
+ Review the reference documentation for any extensions used by your app to look for any breaking changes between versions. For the list of extension versions included in the default bundle, see the `extension.json` project file linked [from this table](#bundle-versions). You can review the [bundle releases page](https://github.com/Azure/azure-functions-extension-bundles/releases) in the bundles repo for specific bundle version tags.
+ Always verify your app locally after upgrading the bundle version to ensure compatibility with the updated extensions. You can use the [func start](<../../11_Reference/functions_core_tools_reference/05_func_start.md#func-start>) command in Azure Functions Core Tools or F5 in Visual Studio or Visual Studio Code to run your function app locally.
+ The way that you trigger extensions to be updated based on changes to the bundle version in the host.json file depends on your app environment:
  + Local project: extensions are updated locally when Core Tools starts, either from the `func start` command or when debugging in your development tools.
  + Function app: extensions are updated when you deploy the updated host.json file to your function app in Azure.
