---
id: "TOOLS/Databricks/MS_Learn/25_Administration/base_environment/03_Create_and_export_an_environment_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace base environments - Create and export an environment specification

[← Use workspace base environments](<02_Use_workspace_base_environments.md>) · [Add a base environment to your workspace →](<04_Add_a_base_environment_to_your_wor.md>) · section 3/5 of [Manage workspace base environments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Configure and manage workspace base environments for serverless compute and for classic compute that manages dependencies with environments in your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The simplest way to create a valid YAML specification is to build the environment in the **Environment** side pane and then use the **Export environment** button to download the YAML file.

1. Open a notebook and connect to serverless compute.
2. Click the **Environment** ![Environment icon.](<../../_media/slidersicon_6a6c6b_48efa1.svg>) button in the notebook's side pane.
3. Under **Base environment**, select **Standard** or use **More** to choose a specific environment version. Databricks recommends using the latest serverless environment version supported by your workspace.
4. In the **Dependencies** field, add whatever dependencies you would like the base environment to have. Click **Add dependency** after you enter each dependency. For more instructions on adding dependencies, see  [Add dependencies to the notebook](<../../18_Compute/dependencies/_index.md>).
5. Click **Apply** on the bottom of the environment pane to ensure the specification is valid.
6. Click the kebab menu icon ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) at the bottom of the environment pane then click **Export environment**.
7. Give the YAML file a name and add to a Workspace folder or Unity Catalog volume.

### Example environment specification

The following example YAML is based on the [MLflow projects environment specification](https://mlflow.org/docs/latest/projects.html#specifying-an-environment). It defines a base environment with a few library dependencies:

```yaml
environment_version: '5'
dependencies:
  - --index-url https://pypi.org/simple
  - -r "/Workspace/Shared/requirements.txt"
  - my-library==6.1
  - /Workspace/Shared/Path/To/simplejson-3.19.3-py3-none-any.whl
  - git+https://github.com/databricks/databricks-cli
```
