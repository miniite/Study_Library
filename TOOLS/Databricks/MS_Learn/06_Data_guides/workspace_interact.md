---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workspace_interact"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/workspace-interact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Programmatically interact with workspace files

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/workspace-interact)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to programmatically read, create, update, and delete workspace files with Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/workspace-interact](https://learn.microsoft.com/en-us/azure/databricks/files/workspace-interact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can interact with workspace files stored in Azure Databricks programmatically. This enables tasks such as:

- Storing small data files alongside notebooks and code.
- Writing log files to directories synced with Git.
- Importing modules using relative paths.
- Creating or modifying an environment specification file.
- Writing output from notebooks.
- Writing output from execution of libraries such as Tensorboard.

You can programmatically create, edit, rename, and delete workspace files in Databricks Runtime 11.3 LTS and above. This functionality is supported for notebooks in Databricks Runtime 16.2 and above, and serverless environment 2 and above.

Note

To disable writing to workspace files, set the cluster environment variable `WSFS_ENABLE_WRITE_SUPPORT=false`. For more information, see [Environment variables](<../18_Compute/configure/_index.md>).

Note

In Databricks Runtime 14.0 and above, the default current working directory (CWD) for code executed locally is the directory containing the notebook or script being run. This is a change in behavior from Databricks Runtime 13.3 LTS and below. See [What is the default current working directory?](<cwd_dbr_14.md>).

On serverless compute, the working directory is not guaranteed, so use absolute paths to reference files. See [Serverless compute limitations](<../18_Compute/limitations/_index.md>).

## Read the locations of files

Use shell commands to read the locations of files, for example, in a repo or in the local filesystem.

To determine the location of files, enter the following:

```bash
%sh ls
```

- **Files aren't in a repo:** The command returns the filesystem `/databricks/driver`.
- **Files are in a repo:** The command returns a virtualized repo such as `/Workspace/Repos/name@domain.com/public_repo_2/repos_file_system`.

## Read data workspace files

You can programmatically read small data files such as `.csv` or `.json` files from code in your notebooks. The following example uses Pandas to query files stored in a `/data` directory relative to the root of the project repo:

```python
import pandas as pd
df = pd.read_csv("./data/winequality-red.csv")
df
```

You can use Spark to read data files. You must provide Spark with the fully qualified path.

- Workspace files in Git folders use the path `file:/Workspace/Repos/<user-folder>/<repo-name>/path/to/file`.
- Workspace files in your personal directory use the path: `file:/Workspace/Users/<user-folder>/path/to/file`.

You can copy the absolute or relative path to a file from the dropdown menu next to the file:

![file drop down menu](<../_media/file_drop_down_0080cf_9ce3f4.png>)

The example below shows the use of `{os.getcwd()}` to get the full path.

```python
import os
spark.read.format("csv").load(f"file:{os.getcwd()}/my_data.csv")
```

Note

In workspaces where DBFS root and mounts are disabled, you can also use `dbfs:/Workspace` to access workspace files with Databricks utilities. This requires Databricks Runtime 13.3 LTS or above. See [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<disable_dbfs_root_mounts/_index.md>).

To learn more about files on Azure Databricks, see [Work with files on Azure Databricks](<files_9adc0c/_index.md>).

## Programmatically create, update, and delete files and directories

You can programmatically manipulate workspace files in Azure Databricks, similar to how you work with files in any standard file system.

Note

In Databricks Runtime 16.2 and above, and serverless environment 2 and above, all programmatic interactions with files is also available for notebooks. For information about converting a file to a notebook, see [Convert a file to a notebook](<../20_Notebooks/notebook_export_import.md#convert>).

Note

The parent directory of a file must already exist before you write to it. Azure Databricks buffers file writes and flushes them to the workspace asynchronously, so writing to a path whose parent directory is missing fails with `AsyncFlushFailedException` after the write call rather than when you make it. Create the parent directory first, as shown in the following example.

The following examples use standard Python packages and functionality to create and manipulate files and directories.

```python
import os

# Create a new directory

os.mkdir('dir1')

# Create a new file and write to it

with open('dir1/new_file.txt', "w") as f:
    f.write("new content")

# Append to a file

with open('dir1/new_file.txt', "a") as f:
    f.write(" continued")

# Delete a file

os.remove('dir1/new_file.txt')

# Delete a directory

os.rmdir('dir1')
```

```python
import shutil

# Copy a dashboard

shutil.copy("my-dashboard.lvdash.json", "my-dashboard-copy.lvdash.json")

# Move a query to a shared folder

shutil.move("test-query.dbquery","shared-queries/")
```

## Resolve duplicate asset names

In some cases, a workspace folder might already contain assets with the same name. For example, two SQL queries might both be named `My query`. This can occur when assets were created before name uniqueness was fully enforced.

When a folder contains duplicate asset names, file-based access to the folder fails, although the assets themselves remain unaffected. You might see errors such as:

- `Name not unique on network` (`OSError: [Errno 76]`)—for example, when you run `ls` or other commands in the web terminal, or list the folder from a notebook.
- `File name conflict` or `RESOURCE_CONFLICT: Duplicate entities detected in the directory`—for example, during Git folder operations.

Note

Duplicate names don't affect the assets themselves. You can still open and use each asset from the workspace browser. Only commands that reach the folder through the file system—such as the web terminal, WSFS, or Git folder operations—are affected.

To find assets with duplicate names, run the following notebook. It scans a folder and its subfolders and lists assets that share the same name. The notebook is read-only and doesn't rename or delete any assets.

#### Find duplicate workspace assets

[Get notebook](https://docs.databricks.com/notebooks/source/find-duplicate-workspace-assets.html)

To resolve duplicate names using the workspace UI:

1. In the workspace browser, open each folder identified by the notebook.
2. Rename or delete duplicate assets until every asset in the folder has a unique name.

After all asset names in the folder are unique, file-based access works again.
