---
id: "TOOLS/Databricks/MS_Learn/18_Compute/environments_mode/01_Requirements_Set_the_dependency_mo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies using environments - Requirements + Set the dependency mode

[← overview](<_index.md>) · [Select a base environment →](<02_Select_a_base_environment.md>) · section 1/3 of [Manage dependencies using environments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use environments to manage dependencies at the workload level on classic compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode](https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

The dependency mode setting is only available on compute that meets the following requirements:

- Databricks Runtime 19 (Beta) or above
- [Standard access mode](<../standard_overview.md>)
- All-purpose compute or classic jobs compute

For support details, see [Limitations](#limitations).

To create a classic compute resource that uses the **Environments** dependency mode:

1. In the workspace sidebar, click ![compute icon](<../../_media/compute_icon_ab0f0a_621374.png>) **Compute** then open the **All-purpose compute** tab.
2. Click **Create compute**.
3. Under **Performance**, select **19 Beta** or above from the Databricks Runtime version drop-down menu.
4. Expand the **Advanced** section, then click **Dependencies**.
5. For **Dependency mode**, keep **Auto** selected to let Azure Databricks resolve the mode, or click **Manual** and select **Environments** to set it yourself. See [Dependency mode options](#dependency-mode-options).

   ![The Dependencies tab in the Advanced section of the compute creation form, with Dependency mode set to Auto and resolving to Environments.](<../../_media/create_environments_mode_cluster_10dd69_8a96c7.png>)
6. Configure the rest of the compute, then click **Create**.

After the compute is running, attach a notebook and configure its environment as described in [Use environments in a notebook](#use-in-notebook).

### Dependency mode options

The **Dependency mode** control has two settings that determine how the mode is chosen:

- **Auto**: Azure Databricks resolves the mode based on the compute configuration. Auto resolves to **Environments** unless the compute specifies Docker, Spark environment variables, or init scripts, in which case it resolves to **Cluster libraries**.
- **Manual**: You select **Environments** or **Cluster libraries** yourself.

When you select **Manual**, choose the mode that fits your needs:

- **Environments**: Manage dependencies at the workload level using base environments. Cluster libraries, Docker, Spark environment variables, and init scripts are disabled. Use this mode to isolate dependencies for each workload.
- **Cluster libraries**: The classic behavior. Install dependencies on the compute using cluster libraries, init scripts, or Docker. Use this mode if your workload requires any of those settings.

### Update an existing compute

If you are editing the settings for existing compute, switching to **Environments** mode is blocked if the compute has incompatible settings, such as init scripts, cluster libraries, or Docker. If you remove the incompatible settings first, you can then edit the dependency mode.

If you switch to **Cluster libraries** mode from **Environments** mode, attached notebooks retain their environment selections but those selections become inactive. If you switch the compute back to **Environments** mode, those selections become active again.

## Use environments in a notebook

To use environments in a notebook, attach the notebook to a classic compute resource that uses the **Environments** dependency mode. After you attach the notebook, configure the notebook's dependencies from the **Environment** side pane ![environment](<../../_media/serverless_environment_icon_aaba6b_b87a17.png>).

![Configuring a notebook's environment from the Environment side pane on a classic compute resource that uses the Environments dependency mode.](<../../_media/environment_mode_gif_2b6490_84bc7c.gif>)
