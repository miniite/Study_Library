---
id: "TOOLS/Databricks/MS_Learn/23_Developers/what_happened_repos"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/what-happened-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What happened to Databricks Repos?

**Learn page** · `upgrade-and-migration-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/what-happened-repos)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Git folders replaced the Databricks Repos feature and what changed.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/what-happened-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/what-happened-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Repos are now called Git folders. Like Repos, Git folders let you sync workspace folders with remote Git repositories for version control.

## What does this change mean for me?

The core functionality hasn't changed, only the terminology. UI operations now refer to "Git folders" instead of "Repos".

Previously, you created a Git-backed folder by selecting **New** > **Repo**:

![The "New" menu option used to refer to a "Repo"](<../_media/repos_ui_old_3277e8_1c7c97.png>)

Now, select **New** > **Git folder**.

![The "New" menu option now asks you to create a "Git folder"](<../_media/repos_ui_new_13b6eb_7dd128.png>)

Git folders simplify working with version-controlled folders:

- **Flexible folder organization**: Create Git folders at any level of the workspace file tree. For example, `/Workspace/Users/<user email>/level_1/level_2/level_3/<Git folder name>`. Repos could only exist at a fixed level like `/Workspace/Repos/<user email>/<Repo name>`.

  Note

  Git folders can contain asset types that Repos don't support, such as Databricks SQL assets and MLflow experiments. Databricks adds serialization support for more asset types over time.
- **Simplified UI**: Work with Git directly in your workspace without navigating to a separate Repos area.

## What changed?

- Git folders can exist outside the `/Repos` directory.
- To create a Git folder, select **New** > **Git folder**. New Git folders appear under `/Workspace/Users/<user-email>/`.
- Git folders can exist at any depth under `/Workspace/Users/<user-email>/`, and you can have multiple Git folders.
- Git folders support [asset types](<supported_artifact_types.md>) that Repos don't. Databricks adds serialization support for more asset types over time.
- Git folders require a remote repository URL. Repos didn't have this requirement.
- For consistent behavior between Git folders and legacy Repos, use Databricks Runtime 15.0 and above.

## What happens to my current Repos?

Repos are now integrated into the workspace UI under `/Workspace/Repos` instead of a separate top-level **Repo** node.

- Existing `/Repos` paths continue to work. Both `/Repos` and `/Workspace/Repos` refer to the same folder, so paths in `jobs`, `dbutils.notebook.run`, and `%run` references don't need to change.
- In rare cases, you might need a one-time workspace modification for this redirection to work. See [References to workspace objects](<../05_Workspace_UI/workspace_assets/01_Note_about_naming_workspace_assets.md#references-to-workspace-objects>).

Databricks recommends creating new Git folders instead of Repos. Colocating Git repos with other workspace assets makes them more discoverable and easier to manage.

### Git folder permissions

Git folders use the same [workspace folder permissions](<../26_Security_compliance/access_control/_index.md>) as other workspace folders. Most Git operations require the `CAN MANAGE` permission.
