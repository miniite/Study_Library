---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/extension_bundles/05_Work_with_preview_extension_bundle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions extension bundles - Work with preview extension bundles

[← Extension bundles support policy](<04_Extension_bundles_support_policy.md>) · [overview ↑](<_index.md>) · section 5/5 of [Azure Functions extension bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use extension bundles to make the correct set of Azure Functions trigger and binding extensions available in your non-.NET function code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles](https://learn.microsoft.com/en-us/azure/azure-functions/extension-bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Keep these considerations in mind when you choose to use a non-GA extension bundle:

- Preview bundles can include features that are still under development and not yet ready for production use. They're intended for evaluation and testing in nonproduction environments.
- Breaking changes occur between preview versions without prior notice. They can include changes to:
  - Trigger and binding definitions.
  - Extensions included in the preview.
  - Performance characteristics and stability.
- Security updates might require you to upgrade versions.
- You must completely test preview bundles in nonproduction environments and avoid using preview bundles in production. When you must use a preview bundle in production, take these extra precautions:
  - Pin your bundle to a specific, well-tested bundle version instead of to a range. Pinning prevents automatic upgrading of your bundle version before you have a chance to verify the update in a nonproduction environment.
  - Move your app to using a GA bundle version as soon as the functionality becomes available in a fully supported bundle release.
- To stay informed about bundle updates, including moving from preview to GA, you should:
  - Monitor releases of preview bundle versions on the [release page for extension bundles](https://github.com/Azure/azure-functions-extension-bundles/releases).
  - Monitor [extension-specific reference documentation](<../functions_triggers_bindings/_index.md>).
  - Review the NuGet package versions of specific preview extensions that you're using.
  - Track significant updates or changes in the change logs published on NuGet.org for each preview extension.

## Related content

- To learn more about binding extensions, see [Register Azure Functions binding extensions](<../functions_bindings_register.md>).
