---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/03_func_pack"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func pack`

[← `func new`](<02_func_new.md>) · [`func run` (v1 only) →](<04_func_run_v1_only.md>) · section 3/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Creates a deployment package that contains your project code in a runnable state. Use this method when you need to manually create a deployment package for your app on your local computer outside of the `func azure functionapp publish` command. By default, `func pack` builds your project when needed. 

For Go function apps, `func pack` builds a Linux x64 deployment package that you can deploy by using the Azure CLI [`az functionapp deployment source config-zip`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip) command.

```command
func pack [<FOLDER_PATH>]
```

By default, `func pack` packages the current directory, and the output .zip file has the same name as the root folder of your project. Run `func pack` in the directory that contains your *host.json* project file. If you need to run `func pack` in another directory, set `<FOLDER_PATH>` as the path to the project root, like `func pack ./myprojectroot`. If the specific .zip file already exists, it's first deleted and then replaced with an updated version.

The `func pack` command supports these options:

| Option     | Description                            |
| ------------------------------------------ | -------------------------------------- |
| **`--output`**, **`-o`** | Sets the path to the location where the deployment .zip package file is created. |
| **`--no-build`** | Project isn't built before packing. For C# apps, use only when you already generated your binaries. For Node.js apps, both `npm install` and `npm run build` are skipped. For Go apps, use only when *bin/app* already contains a Linux x64 binary. |
| **`--skip-install`** | Skips running `npm install` when packing Node.js-based function app. Used to avoid overwriting custom npm modules. |
| **`--build-native-deps`** | Installs Python dependencies locally by using an image that matches the environment used in Azure. When enabled, Core Tools starts a Docker container, builds the app inside that container, and creates a .zip file with all dependencies restored in `.python_packages`. Use this option when running on Windows to avoid potential library issues when you deploy to Linux in Azure. |
