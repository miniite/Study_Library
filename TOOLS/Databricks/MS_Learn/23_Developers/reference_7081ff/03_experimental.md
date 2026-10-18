---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/03_experimental"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - experimental

[← bundle](<02_bundle.md>) · [include →](<04_include.md>) · section 3/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Defines attributes for experimental features.

| Key | Type | Description |
| --- | --- | --- |
| `deployment_history` | Boolean | Whether to record deployment history using the deployment metadata service (DMS), which tracks what changed across deployments. *Added in Databricks CLI version 1.16.0* |
| `immutable_folder` | Boolean | Whether to deploy the bundle to a hidden, read-only folder so that deployed assets can't be modified by non-admin users and running jobs aren't affected by in-progress deployments. See [immutable\_folder](#immutable-folder). *Added in Databricks CLI version 1.6.0* |
| `python` | Map | Deprecated. Use the top-level [python](#python) mapping instead. *Added in Databricks CLI version 0.238.0* |
| `python_wheel_wrapper` | Boolean | Whether to use a Python wheel wrapper. |
| `scripts` | Map | The commands to run. |
| `skip_artifact_cleanup` | Boolean | Determines whether to skip deleting the `.internal` folder within `workspace.artifact_path`. By default, this folder is deleted before uploading new build artifacts (such as Python wheels) during deployment. Set to `true` to preserve existing artifacts across deployments. *Added in Databricks CLI version 0.254.0* |
| `skip_name_prefix_for_schema` | Boolean | Whether to skip adding the prefix (set in `presets.name_prefix` or computed when `mode: development`) to the names of Unity Catalog schemas defined in the bundle. *Added in Databricks CLI version 0.255.0* |
| `use_legacy_run_as` | Boolean | Whether to use the legacy run\_as behavior. |

### immutable\_folder

Important

This feature is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To try it, reach out to your Azure Databricks contact.

Note

This feature requires the [direct deployment engine](<../direct.md>) and that [workspace files are enabled](<../../06_Data_guides/workspace.md>).

If your bundle still uses Terraform, migrate it to the direct deployment engine first. See [Start using direct deployment](<../direct.md#start>).

When the `experimental.immutable_folder` setting is `true`, Declarative Automation Bundles deploy to a hidden, read-only snapshot folder that points to a specific version of the code. Jobs reference notebooks and other workspace files from the snapshot folder, for example:

```
/Workspace/Users/<asp-id>/.snapshots/<bundle-id>/<deployment-id>/files/src/notebook
```

With immutable folders enabled, deployed assets can't be modified by non-admin users, so what is deployed is what actually runs in production. (Workspace admins can still edit files in the snapshot folder.) In addition, files of a job can't be updated during a job run, even when a deployment happens during the run.

Deployments can include up to 10 MB and 1000 files.
