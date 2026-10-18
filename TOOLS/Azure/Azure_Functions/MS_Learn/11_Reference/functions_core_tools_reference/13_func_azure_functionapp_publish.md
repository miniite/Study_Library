---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/13_func_azure_functionapp_publish"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func azure functionapp publish`

[← `func azure functionapp logstream`](<12_func_azure_functionapp_logstream.md>) · [`func azurecontainerapps deploy` →](<14_func_azurecontainerapps_deploy.md>) · section 13/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deploys a Functions project to an existing function app resource in Azure. 

```command
func azure functionapp publish <APP_NAME>
```

For more information, see [Deploy project files](<../../04_Languages_and_Development/functions_run_local/_index.md>).

The following publishing options apply, based on version:

**v4**

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--additional-packages`** | List of packages to install when building native dependencies. For example: `python3-dev libevent-dev`. |
| **`--build`**, **`-b`** | Performs a build action when deploying to a Linux function app. Accepts: `remote` and `local`. |
| **`--build-native-deps`** | Skips generating the `.wheels` folder when you publish Python function apps. |
| **`--csx`** | Publish a C# script (.csx) project. |
| **`--dotnet-cli-params`** | When you publish compiled C# (.csproj) functions, the core tools call `dotnet build --output bin/publish`. Any parameters passed to this option are appended to the command line. |
| **`--dotnet-version`** | For `dotnet-isolated` applications, specifies the target .NET version (for example, `8.0`). |
| **`--force`** | Ignores prepublishing verification in certain scenarios. |
|**`--list-ignored-files`** | Displays a list of files that are ignored during publishing, based on the *.funcignore* file. |
| **`--list-included-files`** | Displays a list of files that are published, which is based on the *.funcignore* file. |
| **`--no-build`** | Project isn't built during publishing. For Python, `pip install` doesn't run. |
| **`--nozip`** | Turns the default `Run-From-Package` mode off. Extracts files to the `wwwroot` folder on the server instead of running them directly from the deployment package. |
| **`--overwrite-settings`**, **`-y`** | Suppresses the prompt to overwrite app settings when you use `--publish-local-settings -i`.|
| **`--publish-local-settings`**, **`-i`** | Publishes settings in local.settings.json to Azure, prompting to overwrite if the setting already exists. If you're using a [local storage emulator](<../../04_Languages_and_Development/functions_develop_local/06_Local_storage_emulator.md#local-storage-emulator>), first change the app setting to an [actual storage connection](#func-azure-storage-fetch-connection-string). |
| **`--publish-settings-only`**, **`-o`** | Publishes only settings and skips the content. Default is prompt. |
| **`--show-keys`** | Adds function keys to the URLs displayed in the logs. |

**v1**

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--overwrite-settings`**, **`-y`** | Suppresses the prompt to overwrite app settings when you use `--publish-local-settings -i`.|
| **`--publish-local-settings`**, **`-i`** | Publishes settings in local.settings.json to Azure, prompting to overwrite if the setting already exists. If you're using the Microsoft Azure Storage Emulator, first change the app setting to an [actual storage connection](#func-azure-storage-fetch-connection-string). |

---

## `func azure storage fetch-connection-string`

Gets the connection string for the specified Azure Storage account.

```command
func azure storage fetch-connection-string <STORAGE_ACCOUNT_NAME>
```

For more information, see [download a storage connection string](<../../04_Languages_and_Development/functions_run_local/10_Work_with_app_settings_locally.md#download-a-storage-connection-string>).
