---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_core_tools_reference/21_func_kubernetes_deploy"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions local runtime and tools reference - `func kubernetes deploy`

[← `func extensions install`](<20_func_extensions_install.md>) · [`func settings list` →](<22_func_settings_list.md>) · section 21/24 of [Azure Functions local runtime and tools reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/24)** - Reference documentation for the Azure Functions CLI and its predecessor, Azure Functions Core Tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deploys a Functions project as a custom Docker container to a Kubernetes cluster.

```command
func kubernetes deploy 
```

This command builds your project as a custom container and publishes it to a Kubernetes cluster. Custom containers must have a Dockerfile. To create an app with a Dockerfile, use the `--docker` option with the [`func init`](#func-init) command. 

The `func kubernetes deploy` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--dry-run`** | Displays the deployment template, without execution. |
| **`--config-map-name`** | Name of an existing config map with [function app settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) to use in the deployment. Requires `--use-config-map`. The default behavior is to create settings based on the `Values` object in the *local.settings.json* file.|
| **`--cooldown-period`** | The cooldown period (in seconds) after all triggers are no longer active before the deployment scales back down to zero, with a default of 300 s. |
| **`--ignore-errors`** | Continue the deployment after a resource returns an error. The default behavior is to stop on error. |
| **`--image-name`** | The name of the image to use for the pod deployment and from which to read functions. |
| **`--keda-version`** | Set the version of KEDA to install. Valid options are: `v1` and `v2` (default). |
| **`--keys-secret-name`** | The name of a Kubernetes Secrets collection to use for storing [access keys](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>). |
| **`--max-replicas`** | Set the maximum replica count to which the Horizontal Pod Autoscaler (HPA) scales. |
| **`--min-replicas`** | Set the minimum replica count below which HPA won't scale. |
| **`--mount-funckeys-as-containervolume`** | Mount the [access keys](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>) as a container volume. |
| **`--name`** | The name used for the deployment and other artifacts in Kubernetes. |
| **`--namespace`** | Set the Kubernetes namespace to deploy to. Defaults to the default namespace. |
| **`--no-docker`** | Read functions from the current directory instead of from an image. Requires mounting the image filesystem. |
| **`--registry`** | When set, a Docker build runs and the image is pushed to a registry of that name. You can't use `--registry` with `--image-name`. For Docker, use your username. |
| **`--polling-interval`** | The polling interval (in seconds) for checking non-HTTP triggers, with a default of 30s. |
| **`--pull-secret`** | The secret used to access private registry credentials. |
| **`--secret-name`** | The name of an existing Kubernetes Secrets collection that has [function app settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) to use in the deployment. The default behavior is to create settings based on the `Values` object in the *local.settings.json* file. |
| **`--show-service-fqdn`** | Display the URLs of HTTP triggers with the Kubernetes FQDN instead of the default behavior of using an IP address. |
| **`--service-type`** | Set the type of Kubernetes Service. Supported values are: `ClusterIP`, `NodePort`, and `LoadBalancer` (default). |
| **`--use-config-map`** | Use a `ConfigMap` object (v1) instead of a `Secret` object (v1) to configure [function app settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>). The map name is set using `--config-map-name`.|
| **`--use-git-hash-version`** | Use the Git hash as the version for the container image. |
| **`--write-configs`** | Output the Kubernetes configurations as YAML files instead of deploying. |
| **`--config-file`** | Output file path when using `--write-configs`. Default: *functions.yaml*. |
| **`--hash-files`** | Files to hash to determine the image version. |
| **`--image-build`** | When set to `false`, skips the Docker build. |
| **`--key-secret-annotations`** | Annotations to add to the keys secret, in `key1=val1,key2=val2` format. |

Core Tools uses the local Docker CLI to build and publish the image. Make sure Docker is already installed locally. Run the `docker login` command to connect to your account.

Azure Functions supports hosting your containerized functions either in Azure Container Apps or in Azure Functions. Azure Functions doesn't officially support running your containers directly in a Kubernetes cluster or in Azure Kubernetes Service (AKS). For more information, see [Linux container support in Azure Functions](<../../06_Hosting_Scale_and_Networking/container_concepts/_index.md>).

## `func kubernetes delete`

Deletes a Functions deployment from a Kubernetes cluster.

```command
func kubernetes delete --name <APP_NAME>
```

The `func kubernetes delete` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--name`** | The name for the deployment and other artifacts in Kubernetes. (Required) |
| **`--namespace`** | Set the Kubernetes namespace. Defaults to the `default` namespace. |
| **`--registry`** | The name of the container registry. |
| **`--image-name`** | The image to use for the pod deployment. |
| **`--keda-version`** | Set the version of KEDA. Valid options are `v1` and `v2` (default). |

## `func kubernetes install`

Installs KEDA in a Kubernetes cluster

```command
func kubernetes install 
```

Installs KEDA to the cluster defined in the kubectl config file.

The `func kubernetes install` command supports these options:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--dry-run`** | Displays the deployment template without execution. |
| **`--keda-version`** | Sets the version of KEDA to install. Valid options are: `v1` and `v2` (default). |
| **`--namespace`** | Installs to a specific Kubernetes namespace. When not set, the default namespace is used. |

For more information, see [Managing KEDA and functions in Kubernetes](<../../08_Deployment_and_Integration/functions_kubernetes_keda.md#managing-keda-and-functions-in-kubernetes>).

## `func kubernetes remove`

Removes KEDA from the Kubernetes cluster defined in the `kubectl` config file.

```command
func kubernetes remove
```

Removes KEDA from the cluster defined in the `kubectl` config file.

The `func kubernetes remove` command supports this option:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--namespace`** | Uninstalls from a specific Kubernetes namespace. When not set, the default namespace is used. | 

For more information, see [Uninstalling KEDA from Kubernetes](<../../08_Deployment_and_Integration/functions_kubernetes_keda.md#uninstalling-keda-from-kubernetes>).

## `func settings add`

Adds a new setting to the `Values` collection in the [local.settings.json file].

```command
func settings add <SETTING_NAME> <VALUE>
```

Replace `<SETTING_NAME>` with the name of the app setting. 

The `func settings add` command supports this option:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connectionString`** | Adds the name-value pair to the `ConnectionStrings` collection instead of the `Values` collection. Use the `ConnectionStrings` collection only when certain frameworks require it. For more information, see [local.settings.json file]. |

## `func settings decrypt`

Decrypts encrypted values in the `Values` collection in the *local.settings.json* file.

```command
func settings decrypt
```

This command also decrypts connection string values in the `ConnectionStrings` collection. In *local.settings.json*, the command sets `IsEncrypted` to `false`. Encrypt local settings to reduce the risk of exposing sensitive information from *local.settings.json*. In Azure, application settings are always stored encrypted.

## `func settings delete`

Removes an existing setting from the `Values` collection in the [local.settings.json file].

```command
func settings delete <SETTING_NAME>
```

Replace `<SETTING_NAME>` with the name of the app setting and `<VALUE>` with the value of the setting. 

The `func settings delete` command supports this option:

| Option     | Description                            |
| ------------ | -------------------------------------- |
| **`--connectionString`** | Removes the name-value pair from the `ConnectionStrings` collection instead of the `Values` collection. |

## `func settings encrypt`

Encrypts the values of individual items in the `Values` collection in the [local.settings.json file].

```command
func settings encrypt
```

The command also encrypts connection string values in the `ConnectionStrings` collection. In *local.settings.json*, the command sets `IsEncrypted` to `true`, which specifies that the local runtime decrypts settings before using them. Encrypt local settings to reduce the risk of exposing sensitive information from *local.settings.json*. In Azure, application settings are always stored as encrypted.
