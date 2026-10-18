---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/14_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - workspace

[← variables](<13_variables.md>) · [Common objects →](<15_Common_objects.md>) · section 14/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Defines the Databricks workspace for the bundle. The bundle configuration file can contain only one top-level `workspace` mapping to specify any non-default Azure Databricks workspace settings to use.

Important

Valid Databricks workspace paths begin with either `/Workspace` or for artifacts, `/Volumes`is also supported. Custom workspace paths are automatically prefixed with `/Workspace`, so if you use any workspace path substitution in your custom path such as `${workspace.file_path}`, you do not need to prepend `/Workspace` to the path.

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | String | The Databricks account ID. *Added in Databricks CLI version 0.296.0* |
| `artifact_path` | String | The artifact path to use within the workspace for both deployments and job runs |
| `auth_type` | String | The authentication type to use, especially important in cases where the Databricks CLI infers an unexpected authentication type. See the [Authorize access to Azure Databricks resources](<../auth.md>). |
| `azure_client_id` | String | The Azure client ID. See [workspace Authentication](#workspace-auth). |
| `azure_environment` | String | The Azure environment. See [workspace Authentication](#workspace-auth). |
| `azure_login_app_id` | String | The Azure login app ID. See [workspace Authentication](#workspace-auth). |
| `azure_tenant_id` | String | The Azure tenant ID. See [workspace Authentication](#workspace-auth). |
| `azure_use_msi` | Boolean | Whether to use MSI for Azure. See [workspace Authentication](#workspace-auth). |
| `azure_workspace_resource_id` | String | The Azure workspace resource ID. See [workspace Authentication](#workspace-auth). |
| `client_id` | String | The client ID for the workspace. See [workspace Authentication](#workspace-auth). |
| `file_path` | String | The file path to use within the workspace for both deployments and job runs. See [workspace.file\_path](#workspace-file_path). |
| `google_service_account` | String | The Google service account name. See [workspace Authentication](#workspace-auth). |
| `host` | String | The Databricks workspace host URL. See [Workspace instance names, URLs, and IDs](<../../05_Workspace_UI/workspace_details.md#workspace-url>). Setting the `host` mapping instructs the Databricks CLI to find a matching profile in your `.databrickscfg` file and then use that profile's fields to determine which Databricks authentication type to use. If multiple profiles with a matching `host` field exist within your `.databrickscfg` file, then you must use the `profile` mapping (or the `--profile` or `-p` command-line options) to specify a profile. |
| `profile` | String | The Databricks workspace profile name. See [workspace.profile](#workspace-profile). |
| `resource_path` | String | The workspace resource path *Added in Databricks CLI version 0.230.0* |
| `root_path` | String | The Databricks workspace root path. See [workspace.root\_path](#workspace-root_path). |
| `state_path` | String | The workspace state path. This key defaults to the default path of `${workspace.root}/state` and represents the path within your workspace to store Terraform state information about deployments. |
| `workspace_id` | Integer | The Databricks workspace ID. *Added in Databricks CLI version 0.285.0* |

#### workspace Authentication

The workspace mapping can also contain mappings to specify the Databricks authentication mechanism to use. If they are not specified within the top-level workspace mapping, they must be specified in a workspace mapping as a child of one or more of the targets in the top-level targets mapping.

- For OAuth machine-to-machine (M2M) authentication, the mapping `client_id` is used. Alternatively, you can set this value in the local environment variable `DATABRICKS_CLIENT_ID`. Or you can create a configuration profile with the `client_id` value and then specify the profile's name with the `profile` mapping (or by using the `--profile` or `-p` options when running the bundle validate, deploy, run, and destroy commands with the Databricks CLI). See [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>).

  Note

  You cannot specify an Azure Databricks OAuth secret value in the bundle configuration file. Instead, set the local environment variable `DATABRICKS_CLIENT_SECRET`. Or you can add the `client_secret` value to a configuration profile and then specify the profile's name with the `profile` mapping (or by using the `--profile` or `-p` options when running the bundle validate, deploy, run, and destroy commands with the Databricks CLI).
- For Azure CLI authentication, the mapping `azure_workspace_resource_id` is used. Alternatively, you can set this value in the local environment variable `DATABRICKS_AZURE_RESOURCE_ID`. Or you can create a configuration profile with the `azure_workspace_resource_id` value and then specify the profile's name with the `profile` mapping (or by using the `--profile` or `-p` options when running the bundle validate, deploy, run, and destroy commands with the Databricks CLI). See [Authenticate with the Azure CLI](<../azure_cli/_index.md>).
- For Azure client secret authentication with service principals, the mappings `azure_workspace_resource_id`, `azure_tenant_id`, and `azure_client_id` are used. Alternatively, you can set these values in the local environment variables `DATABRICKS_AZURE_RESOURCE_ID`, `ARM_TENANT_ID`, and `ARM_CLIENT_ID`, respectively. Or you can create a configuration profile with the `azure_workspace_resource_id`, `azure_tenant_id`, and `azure_client_id` values and then specify the profile's name with the `profile` mapping (or by using the `--profile` or `-p` options when running the bundle validate, deploy, run, and destroy commands with the Databricks CLI). See [Authenticate with Microsoft Entra service principals](<../azure_sp/_index.md>).

  Note

  You cannot specify an Azure client secret value in the bundle configuration file. Instead, set the local environment variable `ARM_CLIENT_SECRET`. Or you can add the `azure_client_secret` value to a configuration profile and then specify the profile's name with the `profile` mapping (or by using the `--profile` or `-p` options when running the bundle validate, deploy, run, and destroy commands with the Databricks CLI).
- For Azure managed identities authentication, the mappings `azure_use_msi`, `azure_client_id`, and `azure_workspace_resource_id` are used. Alternatively, you can set these values in the local environment variables `ARM_USE_MSI`, `ARM_CLIENT_ID`, and `DATABRICKS_AZURE_RESOURCE_ID`, respectively. Or you can create a configuration profile with the `azure_use_msi`, `azure_client_id`, and `azure_workspace_resource_id` values and then specify the profile's name with the `profile` mapping (or by using the `--profile` or `-p` options when running the bundle validate, deploy, run, and destroy commands with the Databricks CLI). See [Authenticate with Azure managed identities](<../azure_mi/_index.md>).
- The `azure_environment` mapping specifies the Azure environment type (such as Public, UsGov, China, and Germany) for a specific set of API endpoints. The default value is `PUBLIC`. Alternatively, you can set this value in the local environment variable `ARM_ENVIRONMENT`. Or you can add the `azure_environment` value to a configuration profile and then specify the profile's name with the `profile` mapping (or by using the `--profile` or `-p` options when running the bundle validate, deploy, run, and destroy commands with the Databricks CLI).
- The `azure_login_app_id` mapping is non-operational and is reserved for internal use.

### workspace.root\_path

This `workspace` mapping can contain a `root_path` mapping to specify a non-default root path to use within the workspace for both deployments and workflow runs, for example:

```yaml
workspace:
  root_path: /Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.name}/my-envs/${bundle.target}
```

By default, for `root_path` the Databricks CLI uses the default path of `/Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.name}/${bundle.target}`, which uses [substitutions](<../variables/01_Substitutions.md#substitutions>).

Important

Do not use a `/Shared` path (such as `/Shared/.bundle/prod/...`) as the production `root_path`. The `/Shared` folder is writable by all workspace users, which means anyone could modify your deployed production code, job definitions, and libraries. Instead, deploy to a folder whose write access is controlled with [folder ACLs](<../../26_Security_compliance/access_control/05_Feature_tables_ACLs.md#folder-acls>), and grant write access only to the identity that deploys the bundle.

Databricks recommends deploying production bundles using a [service principal](<../run_as.md>) and restricting write access on the production `root_path` to that service principal.

### workspace.artifact\_path

This `workspace` mapping can also contain an `artifact_path` mapping to specify a non-default artifact path to use within the workspace for both deployments and job runs, for example:

```yaml
workspace:
  artifact_path: /Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.name}/my-envs/${bundle.target}/artifacts
```

By default, for `artifact_path` the Databricks CLI uses the default path of `${workspace.root}/artifacts`, which uses [substitutions](<../variables/01_Substitutions.md#substitutions>).

Note

The `artifact_path` mapping does not support Databricks File System (DBFS) paths.

### workspace.file\_path

This `workspace` mapping can also contain a `file_path` mapping to specify a non-default file path to use within the workspace for both deployments and job runs, for example:

```yaml
workspace:
  file_path: /Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.name}/my-envs/${bundle.target}/files
```

By default, for `file_path` the Databricks CLI uses the default path of `${workspace.root}/files`, which uses [substitutions](<../variables/01_Substitutions.md#substitutions>).

Important

You cannot specify [custom variables](<../variables/01_Substitutions.md#substitutions>) for these authentication values by using the `${var.*}` syntax.

### workspace.profile

Note

Databricks recommends that you use the `host` mapping (or the `--profile` or `-p` options when running the bundle validate, deploy, run, and destroy commands with the Databricks CLI) instead of the `profile` mapping, as this makes your bundle configuration files more portable.

The `profile` mapping specifies the name of a configuration profile to use to authenticate to this Azure Databricks workspace. This configuration profile maps to the one that you created when you set up the Databricks CLI.
