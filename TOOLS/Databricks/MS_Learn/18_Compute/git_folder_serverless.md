---
id: "TOOLS/Databricks/MS_Learn/18_Compute/git_folder_serverless"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/notebooks/git-folder-serverless"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shared Serverless for Git Folders

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/notebooks/git-folder-serverless)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Shared Serverless for Git Folders to share compute and a pyproject.toml-managed environment across notebooks and files in a Git folder.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/notebooks/git-folder-serverless](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/notebooks/git-folder-serverless); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Shared Serverless for Git Folders provides a single serverless compute resource shared across assets in a Git folder, including notebooks and files. Use Shared Serverless for Git Folders for multi-file authoring without starting a new serverless compute resource or setting up an environment for every notebook or file. The environment is managed by a `pyproject.toml` file at the Git folder root.

## Requirements

To use Shared Serverless for Git Folders:

- Your project must be in a [Git folder](<../23_Developers/repos.md>).
- You must open the Git folder in the Git folder editor.
- If the Git folder contains a root `pyproject.toml` file, the `environment_version` must be set to `5` or later.

## Shared compute and environment

- Notebooks and files in the same Git folder attach to one shared compute resource and use the environment managed by `pyproject.toml`.
- Only assets inside the associated Git folder can attach to the compute resource.
- Python variables defined in one notebook are not available in another notebook.
- A [web terminal](<web_terminal.md>) opened from any attached notebook or file in the Git folder runs on the same compute resource.

## Use Shared Serverless for Git Folders in the Git folder editor

1. In the workspace sidebar, click **Workspace** and navigate to the Git folder.
2. Click **Open in editor**.
3. Open a notebook or file in the Git folder.
4. Click the compute drop-down menu.
5. Select **Shared Serverless for Git Folders**.

   ![Compute drop-down option for shared serverless compute, with a Beta badge and an environment from pyproject.toml](<../_media/git_folder_serverless_compute_selector_0_4f3126.png>)
6. Run the notebook or file to start the compute resource.

To use the same compute from another asset, open another notebook or file in the same Git folder and select **Shared Serverless for Git Folders**. The assets share compute and the environment managed by `pyproject.toml`.

## Manage the environment with `pyproject.toml`

Shared Serverless for Git Folders manages Python dependencies for the entire Git folder with a `pyproject.toml` file at the root of the folder. This differs from standard serverless notebooks, where dependencies configured in the **Environment** side pane apply to one notebook.

You can add dependencies and apply environment changes with notebook commands or by editing `pyproject.toml`.

### Use notebook commands

1. Open a notebook attached to Shared Serverless for Git Folders.
2. Check whether a `pyproject.toml` file exists at the root of the Git folder. If it does not exist, open the **Environment** side pane and click **Create pyproject.toml**.
3. Run `%uv add <package>` to add a dependency to the root `pyproject.toml` file. For example:

   ```python
   %uv add cowsay
   ```
4. Run `%uv sync` to apply the dependencies to the shared environment and generate or update `uv.lock`.

   ```python
   %uv sync
   ```

### Edit `pyproject.toml`

1. In the Git folder editor, check whether a `pyproject.toml` file exists at the root of the Git folder. If it does not exist, open the **Environment** side pane and click **Create pyproject.toml**.
2. Open the `pyproject.toml` file.
3. Manually edit the `dependencies` list. For example:

   ```toml
   [project]
   name = "my-project"
   version = "0.1.0"
   dependencies = [
     "simplejson==3.18.1",
   ]

   [tool.databricks.environment]
   environment_version = "5"
   ```
4. At the top of the `pyproject.toml` file editor, click **Apply** to apply the environment changes to Shared Serverless for Git Folders.

The updated environment is available to notebooks and files attached to the same shared compute resource. To inspect the environment, open the **Environment** side pane. See [Configure the serverless environment](<dependencies/_index.md>) for information about serverless environment versions and installed dependencies.

## Collaborate through Git

Only the user who starts the shared compute resource can run workloads on it. If another user opens the same Git folder, they are blocked from running notebooks or files on the existing compute resource.

Databricks recommends that each collaborator [clone the repository](<../23_Developers/git_operations_with_repos/_index.md>) into a Git folder in their personal workspace folder. Each collaborator then gets a separate compute resource and environment managed by `pyproject.toml` for their clone.

Use branches, commits, pushes, and pulls to exchange changes through the remote Git repository. See [Collaborate in Git folders](<../23_Developers/git_operations_with_repos/_index.md>).

## Limitations

- Compute sharing is scoped to a [serverless usage policy](<../25_Administration/budget_policies.md>). Notebooks and files in the same Git folder that use different usage policies are assigned separate compute resources instead of sharing one.

## Additional resources

- [Serverless compute for notebooks](<notebooks.md>)
- [Configure the serverless environment](<dependencies/_index.md>)
- [Create and manage Git folders](<../23_Developers/git_operations_with_repos/_index.md>)
- [Run shell commands in the web terminal](<web_terminal.md>)
