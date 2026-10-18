---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/20_func_extensions_install"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func extensions install`

[← `func durable start-new`](<19_func_durable_start_new.md>) · [`func kubernetes deploy` →](<21_func_kubernetes_deploy.md>) · section 20/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Manually installs Functions extensions in a non-.NET project or a C# script project. 

```command
func extensions install --package Microsoft.Azure.WebJobs.Extensions.<EXTENSION> --version <VERSION>
```

The `func extensions install` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--configPath`**, **`-c`** | Path of the directory containing the extensions.csproj file. |
| **`--csx`** | Support C# scripting (.csx) projects. |
| **`--force`**, **`-f`** | Update the versions of existing extensions. |
| **`--output`**, **`-o`** | Output path for the extensions. |
| **`--package`**, **`-p`** | Identifier for a specific extension package. When not specified, all referenced extensions are installed, as with `func extensions sync`. |
| **`--source`**, **`-s`** | NuGet feed source when not using NuGet.org. |
| **`--version`**, **`-v`** | Extension package version. |

The following example installs version 5.0.1 of the Event Hubs extension in the local project:

```command
func extensions install --package Microsoft.Azure.WebJobs.Extensions.EventHubs --version 5.0.1
```

These considerations apply when using `func extensions install`:

+ For compiled C# projects (both in-process and isolated worker process), use standard NuGet package installation methods instead, like `dotnet add package`.

+ To manually install extensions by using Core Tools, you must have the [.NET SDK](https://dotnet.microsoft.com/download) installed.

+ When possible, you should instead use [extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>). Here are some reasons why you might need to install extensions manually:

    + You need to access a specific version of an extension not available in a bundle.
    + You need to access a custom extension not available in a bundle.
    + You need to access a specific combination of extensions not available in a single bundle.

+ Before you can manually install extensions, you must first remove the [`extensionBundle`](<../functions_host_json/05_extensionBundle.md#extensionbundle>) object from the *host.json* file that defines the bundle. No action is taken when an extension bundle is already set in your *host.json* file.

+ The first time you explicitly install an extension, a .NET project file named *extensions.csproj* is added to the root of your app project. This file defines the set of NuGet packages required by your functions. While you can work with the [NuGet package references](https://learn.microsoft.com/en-us/nuget/consume-packages/package-references-in-project-files) in this file, Core Tools lets you install extensions without having to manually edit this C# project file.

## `func extensions sync`

Installs all extensions required by your function app.

The `func extensions sync` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--configPath`**, **`-c`** | Path of the directory containing the `extensions.csproj` file.|
| **`--csx`** |   Supports C# scripting (.csx) projects. |
| **`--output`**, **`-o`** |  Output path for the extensions. |

Regenerates a missing `extensions.csproj` file. Takes no action when an extension bundle is defined in your `host.json` file.
