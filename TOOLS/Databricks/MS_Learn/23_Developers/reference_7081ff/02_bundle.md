---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/02_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - bundle

[← artifacts](<01_artifacts.md>) · [experimental →](<03_experimental.md>) · section 2/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The bundle attributes when deploying to this target.

A bundle configuration file must contain only one top-level `bundle` mapping.

This `bundle` mapping must contain a `name` mapping that specifies a programmatic (or logical) name for the bundle. The following example declares a bundle with the programmatic (or logical) name `hello-bundle`.

```yaml
bundle:
  name: hello-bundle
```

A `bundle` mapping can also be a child of one or more of the targets in the top-level [targets](#targets) mapping. Each of these child `bundle` mappings specify any non-default overrides at the target level.

| Key | Type | Description |
| --- | --- | --- |
| `cluster_id` | String | The ID of a cluster to use to run the bundle. This key enables you to specify the ID of a cluster to use as an override for clusters defined elsewhere in the bundle configuration file. For information about how to retrieve the ID of a cluster, see [Compute resource URL and ID](<../../05_Workspace_UI/workspace_details.md#cluster-url>). The `cluster_id` override is intended for development-only scenarios and is only supported for the target that has its `mode` mapping set to `development`. For more information about the `target` mapping, see [targets](#targets). |
| `compute_id` | String | Deprecated. The ID of the compute to use to run the bundle. |
| `databricks_cli_version` | String | The Databricks CLI version to use for the bundle. See [bundle.databricks\_cli\_version](#bundle-databricks_cli_version). |
| `deployment` | Map | The definition of the bundle deployment. For supported attributes see [Declarative Automation Bundles deployment modes](<../deployment_modes.md>). See [bundle.deployment](#bundledeployment). |
| `engine` | String | The deployment engine to use. In Databricks CLI versions below 1.20.0, valid values are `direct` and `terraform`. In versions 1.20.0 and above, only `direct` is valid. This configuration takes priority over the `DATABRICKS_BUNDLE_ENGINE` environment variable. For information about the direct deployment engine, see [Migrate to the direct deployment engine](<../direct.md>). *Added in Databricks CLI version 0.295.0* |
| `git` | Map | The Git version control details that are associated with your bundle. For supported attributes see [git](#git). |
| `name` | String | The name of the bundle. |
| `uuid` | String | Reserved. A Universally Unique Identifier (UUID) for the bundle that uniquely identifies the bundle in internal Databricks systems. This is generated when a bundle project is initialized using a Databricks template (using the `databricks bundle init` command). *Added in Databricks CLI version 0.236.0* |

### bundle.databricks\_cli\_version

The `bundle` mapping can contain a `databricks_cli_version` mapping that constrains the Databricks CLI version required by the bundle. This can prevent issues caused by using mappings that are not supported in a certain version of the Databricks CLI.

The Databricks CLI version conforms to [semantic versioning](https://semver.org/) and the `databricks_cli_version` mapping supports specifying [version constraints](https://github.com/Masterminds/semver?tab=readme-ov-file#checking-version-constraints). If the current `databricks --version` value is not within the bounds specified in the bundle's `databricks_cli_version` mapping, an error occurs when `databricks bundle validate` is executed on the bundle. The following examples demonstrate some common version constraint syntax:

```yaml
bundle:
  name: hello-bundle
  databricks_cli_version: '0.218.0' # require Databricks CLI 0.218.0
```

```yaml
bundle:
  name: hello-bundle
  databricks_cli_version: '0.218.*' # allow all patch versions of Databricks CLI 0.218
```

```yaml
bundle:
  name: my-bundle
  databricks_cli_version: '>= 0.218.0' # allow any version of Databricks CLI 0.218.0 or higher
```

```yaml
bundle:
  name: my-bundle
  databricks_cli_version: '>= 0.218.0, <= 1.0.0' # allow any Databricks CLI version between 0.218.0 and 1.0.0, inclusive
```

### bundle.deployment

**`Type: Map`**

The definition of the bundle deployment

| Key | Type | Description |
| --- | --- | --- |
| `deployment_id` | String | The ID the deployment metadata service assigned to this bundle's deployment. Output only. *Added in Databricks CLI version 1.16.0* |
| `fail_on_active_runs` | Boolean | Whether to fail on active runs. If this is set to true a deployment that is running can be interrupted. |
| `latest_version_id` | Integer | The most recent version the deployment metadata service recorded for this deployment. Output only. *Added in Databricks CLI version 1.16.0* |
| `lock` | Map | The deployment lock attributes. See [bundle.deployment.lock](#bundledeploymentlock). |

#### bundle.deployment.lock

**`Type: Map`**

The deployment lock attributes.

| Key | Type | Description |
| --- | --- | --- |
| `enabled` | Boolean | Whether this lock is enabled. |
| `force` | Boolean | Whether to force this lock if it is enabled. |
