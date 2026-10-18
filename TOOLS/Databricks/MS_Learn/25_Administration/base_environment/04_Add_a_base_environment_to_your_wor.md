---
id: "TOOLS/Databricks/MS_Learn/25_Administration/base_environment/04_Add_a_base_environment_to_your_wor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage workspace base environments - Add a base environment to your workspace

[← Create and export an environment specification](<03_Create_and_export_an_environment_s.md>) · [Update a base environment →](<05_Update_a_base_environment.md>) · section 4/5 of [Manage workspace base environments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Configure and manage workspace base environments for serverless compute and for classic compute that manages dependencies with environments in your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/base-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add the environment specification as a base environment to the workspace:

1. In the workspace, go to **Settings**.
2. Under **Workspace admin**, select **Compute**.
3. Next to **Base environments for serverless compute**, click **Manage**.
4. Click **Create**.
5. Give your base environment a name. This is the name that users will see in the **Base environment** dropdown menu.
6. Select the environment specification YAML file using the file picker. You can browse workspace files or Unity Catalog volumes.
7. Select whether the base environment should be set as the default for all new notebooks.
8. (Optional) To set a custom base environment ID, expand **Advanced** and enter a value in **Base environment ID**. The ID must contain only lowercase letters, numbers, and hyphens, with no leading or trailing hyphens. If you don't provide an ID, Azure Databricks generates one automatically. The ID cannot be edited after the base environment is created.
9. Click **Create**.

The base environment will start building. Check the **Status** column in the list of base environments. It will change to **Ready to use** when it's ready.

### Build for serverless GPU compute (AI Runtime)

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

When creating a base environment, you can optionally enable the **Build for Serverless GPU Compute** checkbox to build the environment for GPU workloads. This creates a GPU-compatible version of the base environment that appears in the **GPU** tab.

The base environments management page has two tabs:

- **CPU**: Lists base environments for serverless compute (non-GPU workloads).
- **GPU**: Lists base environments for AI Runtime. This tab also shows AI environment rows that correspond to AI base environments. For more information, see [Databricks AI environment](<../../15_Machine_learning/environment/_index.md>).

**Standard Latest** refers to the latest stable standard base environment version provided by Databricks.

Note

[Usage records](<../billing/_index.md>) associated with building and refreshing base environments have the `billing_origin_product` column set to `BASE_ENVIRONMENTS`. Additionally, the specific base environment ID is populated in the `usage_metadata.base_environment_id` column.

## Set the workspace's default base environment

By default, serverless notebooks in a workspace don't use a base environment. Workspace admins can select a base environment to apply to all new notebooks by default.

1. In the workspace, go to **Settings**.
2. Under **Workspace admin**, select **Compute**.
3. Next to **Base environments for serverless compute**, click **Manage**.
4. Click the star icon next to the base environment to set it as the default.

All new serverless notebooks will now default to the selected base environment.
