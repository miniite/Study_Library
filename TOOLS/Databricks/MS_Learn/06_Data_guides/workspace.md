---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are workspace files?

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/workspace)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn what workspace files are and how to interact with them on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/workspace](https://learn.microsoft.com/en-us/azure/databricks/files/workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace files are the files stored and managed in the Databricks workspace file system. Workspace files can be almost any type of file. Common examples include the following:

- Notebooks (`.ipynb`)
- Source notebooks (`.py`, `.sql`, `.r`, and `.scala`)
- SQL queries (`.dbquery.ipynb`)
- Dashboards (`.lvdash.json`)
- Alerts (`.dbalert.json`)
- Python files (`.py`) files used in custom modules
- YAML configuration (`.yaml` or `.yml`)
- Markdown (`.md`) files, such as `README.md`
- Text files (`.txt`) or other small data files (`.csv`)
- Libraries (`.whl`, `.jar`)
- Log files (`.log`)

Note

Genie Agents and experiments cannot be workspace files.

For recommendations on working with files, see [Recommendations for files in volumes and workspace files](<files_recommendations.md>).

Your Azure Databricks workspace file tree can contain folders attached to a Git repository called "Databricks Git folders". Git folders have some additional file type limitations. For a list of file types supported in Git folders (formerly "Repos"), see [Supported asset types in Git folders](<../23_Developers/supported_artifact_types.md>).

Important

Workspace files are enabled everywhere by default in Databricks Runtime version 11.2. For production workloads, use Databricks Runtime 11.3 LTS or above. Contact your workspace administrator if you cannot access this functionality.

## What can you do with workspace files?

Azure Databricks provides functionality similar to local development for many workspace file types, including a built-in file editor. Not all use cases for all file types are supported.

You can create, edit, and manage access to workspace files using familiar patterns from notebook interactions. You can use relative paths for library imports from workspace files, similar to local development. For more details, see:

- [Workspace files basic usage](<workspace_basics.md>)
- [Programmatically interact with workspace files](<workspace_interact.md>)
- [Work with Python and R modules](<workspace_modules.md>)
- [Display images](<../20_Notebooks/notebook_media.md#display-images>)
- [Manage Databricks notebooks](<../20_Notebooks/notebooks_manage.md>)
- [File ACLs](<../26_Security_compliance/access_control/_index.md>)
- [Python unit testing in the workspace](<python_unit_tests.md>)

Init scripts stored in workspace files have special behavior. You can use workspace files to store and reference init scripts in any Databricks Runtime versions. See [Store init scripts in workspace files](<workspace_init_scripts.md>).

Note

In Databricks Runtime 14.0 and above, the default current working directory (CWD) for code executed locally is the directory containing the notebook or script being run. This is a change in behavior from Databricks Runtime 13.3 LTS and below. See [What is the default current working directory?](<cwd_dbr_14.md>).

On serverless compute, the working directory is not guaranteed, so use absolute paths to reference files. See [Serverless compute limitations](<../18_Compute/limitations/_index.md>).

## Limitations

- If your workflow uses source code located in a [remote Git repository](<../07_Data_Engineering/git/_index.md>), you cannot write to the current directory or write using a relative path. Write data to other location options.
- In standard Git folders, you cannot use `git` commands when you save to workspace files, and the creation of `.git` directories is not allowed. Git folders with [Git CLI access](<../23_Developers/git_operations_with_repos/_index.md>), support standard `git` commands. See [When does a Git folder get Git CLI access?](<../23_Developers/git_operations_with_repos/_index.md>).
- Executors cannot write to workspace files.
- Symlinks are only supported for target directories under the `/Workspace` root folder, such as `os.symlink("/Workspace/Users/someone@example.com/Testing", "Testing")`.
- Workspace files can't be accessed from [user-defined functions (UDFs)](<../23_Developers/udf/_index.md>) on clusters with [standard access mode](<../18_Compute/configure/10_Advanced_settings.md#access-modes>) on Databricks Runtime 14.2 and below.
- Notebooks are only supported as workspace files on Databricks Runtime 16.2 and above, and on [serverless environment 2](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/two) and above.
- A notebook cannot be imported as a Python module on Databricks Runtime 16.0 and above. Instead, [change the notebook format](<../05_Workspace_UI/workspace_assets/_index.md>), or if you want the code to be imported, refactor the notebook into a Python file.
- Queries, alerts, and dashboards are only supported as workspace files on Databricks Runtime 16.4 and above, and on [serverless environment 2](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/two) and above. In addition, these workspace files can't be renamed.
- Only notebooks and files support viewing and editing using file system commands, such as `%sh ls`.

### File size limit

- Workspace file size is limited to 500MB. Operations that attempt to download or create files larger than this limit will fail.

### File access permission limit

Permission to access files in folders under `/Workspace` expires after 36 hours for interactive compute and after 30 days for jobs. Databricks recommends running long executions as jobs if they need `/Workspace` file access.

A job that runs continuously for more than 30 days loses access to files under `/Workspace`. To retain access, restart the job at least once every 30 days. This also applies to jobs that use source code from a [remote Git repository](<../07_Data_Engineering/git/_index.md>), because the job reads the checked-out repository from a path under `/Workspace`.

## Enable workspace files

To enable support for non-notebook files in your Databricks workspace, call the [/api/2.0/workspace-conf](https://docs.databricks.com/api/workspace/workspaceconf/setstatus) REST API from a notebook or other environment with access to your Databricks workspace. Workspace files are **enabled** by default.

To enable or re-enable support for non-notebook files in your Databricks workspace, call the `/api/2.0/workspace-conf` and get the value of the `enableWorkspaceFilesystem` key. If it is set to `true`, non-notebook files are already enabled for your workspace.

The following example demonstrates how you can call this API from a notebook to check if workspace files are disabled and if so, re-enable them.

#### Example: Notebook for re-enabling Databricks workspace file support

[Get notebook](https://docs.databricks.com/notebooks/source/files/turn-on-files.html)
