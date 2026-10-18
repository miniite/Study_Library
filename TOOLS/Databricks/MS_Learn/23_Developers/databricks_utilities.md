---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_utilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/databricks-utilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Utilities with Databricks Connect for Python

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/databricks-utilities)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks Utilities with Databricks Connect for Python. Databricks Connect allows you to connect popular applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/databricks-utilities](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/databricks-utilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This article describes how to use [Databricks Utilities](<databricks_utils/_index.md>) with Databricks Connect for Python. Databricks Connect enables you to connect popular IDEs, notebook servers, and custom applications to Azure Databricks clusters. See [Databricks Connect](<databricks_connect_fba110.md>).

Before you begin to use Databricks Connect, you must [set up the Databricks Connect client](<install_44c0b6.md>).

For the Scala version of this article, see [Databricks Utilities with Databricks Connect for Scala](<databricks_utilities_f33a55.md>).

## Available Databricks Utilities

You use Databricks Connect to access Databricks Utilities as follows:

- Use the `WorkspaceClient` class's `dbutils` variable to access Databricks Utilities. The `WorkspaceClient` class belongs to the [Databricks SDK for Python](https://pypi.org/project/databricks-sdk) and is included in Databricks Connect.
- Use `dbutils.fs` to access the Databricks Utilities [fs](<databricks_utils/04_File_system_utility_dbutils_fs.md#file-system-utility-dbutilsfs>) utility.
- Use `dbutils.secrets` to access the Databricks Utilities [secrets](<databricks_utils/07_Secrets_utility_dbutils_secrets.md#secrets-utility-dbutilssecrets>) utility.

No Databricks Utilities functionality other than the preceding utilities are available through `dbutils`.

Tip

You can also use the included Databricks SDK for Python to access any available Databricks REST API, not just the preceding Databricks Utilities APIs. See [databricks-sdk](https://pypi.org/project/databricks-sdk) on PyPI.

## Intialize the WorkspaceClient

To initialize `WorkspaceClient`, you must provide enough information to authenticate an Databricks SDK with the workspace. For example, you can:

- Hard-code the workspace URL and your access token directly within your code, and then initialize `WorkspaceClient` as follows. Although this option is supported, Databricks **does not recommend** this option, as it can expose sensitive information, such as access tokens, if your code is checked into version control or otherwise shared:

  ```python
  from databricks.sdk import WorkspaceClient

  w = WorkspaceClient(host  = f"https://{retrieve_workspace_instance_name()}",
                      token = retrieve_token())
  ```
- Create or specify a [configuration profile](<config_profiles.md>) that contains the fields `host` and `token`, and then intialize the `WorkspaceClient` as follows:

  ```python
  from databricks.sdk import WorkspaceClient

  w = WorkspaceClient(profile = "<profile-name>")
  ```
- Set the environment variables `DATABRICKS_HOST` and `DATABRICKS_TOKEN` in the same way you set them for Databricks Connect, and then initialize `WorkspaceClient` as follows:

  ```python
  from databricks.sdk import WorkspaceClient

  w = WorkspaceClient()
  ```

The Databricks SDK for Python does not recognize the `SPARK_REMOTE` environment variable for Databricks Connect.

For additional Azure Databricks authentication options for the Databricks SDK for Python, as well as how to initialize `AccountClient` within the Databricks SDKs to access available Databricks REST APIs at the account level instead of at the workspace level, see [databricks-sdk](https://pypi.org/project/databricks-sdk) on PyPI.

## Example: Create a file in a volume

The following example shows how to use the Databricks SDK for Python to automate Databricks Utilities. This example creates a file named `zzz_hello.txt` in a Unity Catalog volume's path within the workspace, reads the data from the file, and then deletes the file. This example assumes that the environment variables `DATABRICKS_HOST` and `DATABRICKS_TOKEN` have already been set:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

file_path = "/Volumes/main/default/my-volume/zzz_hello.txt"
file_data = "Hello, Databricks!"
fs = w.dbutils.fs

fs.put(
  file      = file_path,
  contents  = file_data,
  overwrite = True
)

print(fs.head(file_path))

fs.rm(file_path)
```

See also [Interaction with dbutils](https://databricks-sdk-py.readthedocs.io/en/latest/dbutils.html) in the Databricks SDK for Python documentation.
