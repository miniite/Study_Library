---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json/05_extensionBundle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 2.x and later - extensionBundle

[← customHandler](<04_customHandler.md>) · [functionTimeout →](<06_functionTimeout.md>) · section 5/10 of [host.json reference for Azure Functions 2.x and later](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Describes the various available settings for the Azure Functions host that can be set in the host.json file for the Functions v4 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Extension bundles let you add a compatible set of Functions binding extensions to your function app. To learn more, see [Extension bundles for local development](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>).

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

## functions

A list of functions that the job host runs. An empty array means run all functions. Intended for use only when [running locally](<../../04_Languages_and_Development/functions_run_local/_index.md>). In function apps in Azure, you should instead follow the steps in [How to disable functions in Azure Functions](<../../06_Hosting_Scale_and_Networking/disable_function.md>) to disable specific functions rather than using this setting.

```json
{
    "functions": [ "QueueProcessor", "GitHubWebHook" ]
}
```
