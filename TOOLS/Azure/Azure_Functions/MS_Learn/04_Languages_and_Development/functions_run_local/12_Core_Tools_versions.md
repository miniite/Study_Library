---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/12_Core_Tools_versions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Core Tools versions

[← Configure binding extensions](<11_Configure_binding_extensions.md>) · [overview ↑](<_index.md>) · section 12/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Major versions of Azure Functions Core Tools are linked to specific major versions of the Azure Functions runtime. For example, version 4.x of Core Tools supports version 4.x of the Functions runtime. This version is the recommended major version of both the Functions runtime and Core Tools. You can determine the latest release version of Core Tools in the [Azure Functions Core Tools repository](https://github.com/Azure/azure-functions-core-tools/releases/latest).

<a name="in-process-minimum-version"></a> 
Starting with version 4.0.6517 of the Core Tools, in-process model projects must reference [version 4.5.0 or later of `Microsoft.NET.Sdk.Functions`](https://www.nuget.org/packages/Microsoft.NET.Sdk.Functions). If an earlier version is used, the `func start` command will error.

Run the following command to determine the version of your current Core Tools installation:

```console
func --version
``` 

Unless otherwise noted, the examples in this article are for version 4.x. 

The following considerations apply to Core Tools installations:

+ You can only install one version of Core Tools on a given computer. 

+ When upgrading to the latest version of Core Tools, you should use the same method that you used for original installation to perform the upgrade. For example, if you used an MSI on Windows, uninstall the current MSI and install the latest one. Or if you used npm, rerun the `npm  install command`.  

+ Version 2.x and 3.x of Core Tools were used with versions 2.x and 3.x of the Functions runtime, which have reached their end of support. For more information, see [Azure Functions runtime versions overview](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>).  

For historical information about Core Tools 1.x, see the [runtime 1.x legacy reference](<../../10_Migration_Guides/functions_runtime_1x_legacy/_index.md>). To return a runtime 1.x app to full support, [migrate it to runtime 4.x](<../../10_Migration_Guides/migrate_version_1_version_4/_index.md>).

## Related content

- [Create and deploy function code to Azure using Visual Studio Code](https://learn.microsoft.com/en-us/training/modules/develop-test-deploy-azure-functions-with-core-tools/)
- [Azure Functions Core Tools on GitHub](https://github.com/azure/azure-functions-cli)
- [File a bug or feature request](https://github.com/azure/azure-functions-cli/issues)

[extension bundles]: extension-bundles.md
[func azure functionapp publish]: functions-core-tools-reference.md?tabs=v2#func-azure-functionapp-publish

[Long-Term Support (LTS) version of .NET Core]: https://dotnet.microsoft.com/platform/support/policy/dotnet-core#lifecycle
