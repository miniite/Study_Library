---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr/01_Install_extension_Install_bundle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Extension for Azure Functions - Install extension + Install bundle

[← overview](<_index.md>) · [Migrate from the Dapr extension →](<02_Migrate_from_the_Dapr_extension.md>) · section 1/9 of [Dapr Extension for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn to use the Dapr triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Install extension

The extension NuGet package you install depends on the C# mode [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) or [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) you're using in your function app:

**In-process**

This extension is available by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.Dapr), version 1.0.0.

Using the .NET CLI:

```dotnetcli
dotnet add package Microsoft.Azure.WebJobs.Extensions.Dapr
``` 

**Isolated process**

Add the extension to your project by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Dapr), version 1.0.0.

Using the .NET CLI:

```dotnetcli
dotnet add package Microsoft.Azure.Functions.Worker.Extensions.Dapr
``` 

---

For existing apps that use the Dapr extension, which retires on April 20, 2027, select the bundle your app uses and add or replace the following code in your `host.json` file. These version ranges exclude the versions scheduled to remove the Dapr extension.

The selected older bundle must be available to your app. Setting a version range doesn't change the contents of the bundles preinstalled in Linux images or available on disk on Windows SKUs. Continuing to pin an older bundle doesn't extend support beyond April 20, 2027, or change the removal date.

**Main bundle**

The Dapr extension is scheduled for removal on April 20, 2027, starting with main extension bundle version 4.42.0.

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle",
    "version": "[4.*, 4.42.0)"
  }
}
```

**Preview bundle**

The Dapr extension is scheduled for removal on April 20, 2027, starting with preview extension bundle version 4.60.0.

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle.Preview",
    "version": "[4.*, 4.60.0)"
  }
}
```

---
