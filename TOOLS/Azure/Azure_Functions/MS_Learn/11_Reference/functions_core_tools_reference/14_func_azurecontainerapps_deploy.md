---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/14_func_azurecontainerapps_deploy"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func azurecontainerapps deploy`

[← `func azure functionapp publish`](<13_func_azure_functionapp_publish.md>) · [`func durable get-instances` →](<15_func_durable_get_instances.md>) · section 14/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deploys a containerized function app to an Azure Container Apps environment. The default host storage account, function app, and the environment must already exist. For more information, see [Azure Container Apps hosting of Azure Functions](<../../06_Hosting_Scale_and_Networking/functions_container_apps_hosting/_index.md>).  

```command
func azurecontainerapps deploy --name <APP_NAME> --environment <ENVIRONMENT_NAME> --storage-account <STORAGE_CONNECTION> --resource-group <RESOURCE_GROUP> --image-name <IMAGE_NAME> --registry-server <REGISTRY_SERVER> --registry-username <USERNAME> --registry-password <PASSWORD>
```

The following deployment options apply:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--environment`** | The name of an existing Container Apps environment.| 
| **`--image-build`** | Set to `true` to skip the local Docker build. |
| **`--image-name`** | The name of an existing container image in a container registry, including the tag name. |
| **`--location`** | Region for the deployment. Ideally, this region is the same as the environment and storage account resources. |
| **`--name`** | The name used for the function app deployment in the Container Apps environment. This name also appears when managing the function app in the portal. The name must be unique in the environment. | 
| **`--registry`** | When set, a Docker build runs and the image is pushed to the registry set in `--registry`. You can't use `--registry` with `--image-name`. For Docker Hub, also use `--registry-username`. |
| **`--registry-password`** | The password or token used to retrieve the image from a private registry.|
| **`--registry-username`** | The username used to retrieve the image from a private registry.|
| **`--resource-group`** | The resource group in which to create the functions-related resources.|
| **`--storage-account`** | The connection string for the storage account to be used by the function app.|
| **`--worker-runtime`** | Sets the runtime language of the function app. This parameter is only used with `--image-name` and `--image-build`; otherwise the language is determined during the local build. Supported values are: `dotnet`, `dotnetIsolated`, `node`, `python`, `powershell`, and `custom` (for custom handlers). |

> **Important**
> Storage connection strings and other service credentials are important secrets. Securely store any script files that use `func azurecontainerapps deploy` and don't store them in any publicly accessible source control.

## `func deploy`

The `func deploy` command is deprecated. Instead, use [`func kubernetes deploy`](#func-kubernetes-deploy).

## `func bundles add`

Adds extension bundle configuration to the *host.json* file.

```command
func bundles add
```

The `func bundles add` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--force`**, **`-f`** | Overwrites existing extension bundle configuration if present. |
| **`--channel`**, **`-c`** | Extension bundle release channel. Supported values are: `GA` (default), `Preview`, and `Experimental`. |

## `func bundles download`

Downloads the extension bundle that's configured in *host.json*.

```command
func bundles download
```

The `func bundles download` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--force`**, **`-f`** | Forces a redownload of the extension bundle even if it's already present. |

## `func bundles list`

Lists downloaded extension bundles.

```command
func bundles list
```

## `func bundles path`

Gets the path to the downloaded extension bundle.

```command
func bundles path
```

## `func durable delete-task-hub`

Deletes all storage artifacts in the Durable Functions task hub.

```command
func durable delete-task-hub
```

The `func durable delete-task-hub` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connection-string-setting`** | Name of the setting that contains the storage connection string to use. |
| **`--task-hub-name`** | Name of the Durable task hub to use. |

For more information, see the [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-hubs).

## `func durable get-history`

Returns the history of a specified orchestration instance.

```command
func durable get-history --id <INSTANCE_ID>
```

The `func durable get-history` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--id`** | ID of an orchestration instance. (Required) |
| **`--connection-string-setting`** | Name of the setting that has the storage connection string to use. |
| **`--task-hub-name`** | Name of the Durable task hub to use. |

For more information, see the [Durable Functions documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-instance-management#query-instances).
