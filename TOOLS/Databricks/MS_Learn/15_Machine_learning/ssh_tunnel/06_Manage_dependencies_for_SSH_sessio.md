---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/06_Manage_dependencies_for_SSH_sessio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - Manage dependencies for SSH sessions

[← Run Python and notebooks in the SSH session](<05_Run_Python_and_notebooks_in_the_SS.md>) · [SSH tunnel limitations →](<07_SSH_tunnel_limitations.md>) · section 6/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Choose dependency management for your compute type:

- For serverless compute, use a [workspace base environment](#workspace-base-environments) with a supported serverless environment version.
- For classic compute, use [cluster libraries](#cluster-libraries) for dependencies that persist across restarts.
- For dependencies scoped to a project session, use a [setup notebook](#setup-notebook).

For non-Python packages, see [Non-Python dependencies](#init-scripts).

### Workspace base environments (recommended for serverless and AI Runtime)

Note

This feature requires the **Serverless workspace base environment support in Jobs** preview to be enabled. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Use a [workspace base environment](<../../25_Administration/base_environment/_index.md>) with serverless environment version 4 or below to pre-configure Python dependencies. The SSH tunnel does not support `--base-environment` with serverless environment version 5 or above. Create a base environment using the [workspace UI](<../../25_Administration/base_environment/_index.md>) or the Databricks CLI [databricks environments create-workspace-base-environment](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/environments-commands) command.

Specify the environment using the `--base-environment` option when connecting:

```bash
databricks ssh connect --base-environment my-workspace-env
```

The `--base-environment` option accepts a display name, a workspace YAML path, or a resource ID. You cannot combine it with `--cluster`. See [databricks ssh connect](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/ssh-commands#connect).

### Cluster libraries (recommended for classic compute)

Install dependencies using the workspace UI under **Compute > Libraries**. These persist across cluster restarts and are available in `pythonEnv-xxx`. See [Cluster libraries](<../../18_Compute/cluster_libraries.md>).

### Non-Python dependencies

To persist non-Python dependencies, use an init script that installs the packages when the compute starts. Optionally, store the packages in a Unity Catalog volume and reference them from the init script. See [What are init scripts?](<../../18_Compute/init_scripts.md>).

### Project-specific notebook setup

For project-scoped dependencies, run a notebook containing `%pip install` commands at the start of each session:

```python
# Install from pyproject.toml
%pip install .

# Install from a requirements file
%pip install -r requirements.txt

# Install a wheel from Volumes or Workspace
%pip install /Volumes/catalog/schema/volume/your_library.whl
```

`%pip` commands include Databricks-specific guardrails and propagate dependencies to Spark executor nodes. This enables user-defined functions (UDFs) with custom dependencies.

For more examples, see [Manage libraries with `%pip` commands](<../../18_Compute/notebooks_python_libraries/_index.md>).

You do not need to rerun the setup notebook if you reconnect before the SSH server shuts down. By default, the server shuts down 10 minutes after the last client disconnects. To change this delay, use `--shutdown-delay` with the command for your connection method:

- For a reusable classic compute connection, set the delay with [databricks ssh setup](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/ssh-commands#setup). The generated SSH host entry applies the delay when you connect from your IDE or run `ssh <connection-name>`.
- For a direct CLI connection, set the delay with [databricks ssh connect](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/ssh-commands#connect).

Note

Multiple SSH sessions on the same cluster share one virtual environment.

## Use Git in an SSH session

Note

This feature requires the **Git CLI support for Git folders** preview to be enabled. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

You can use the Git CLI in the SSH tunnel with newly created Git folders and the Git credentials you've configured in the Databricks workspace. See [Use Git CLI commands](<../../23_Developers/git_operations_with_repos/_index.md>).

If the CLI prompts for credentials instead of picking them up automatically, you must connect your Git provider to Databricks. See [Connect your Git provider to Databricks](<../../23_Developers/get_access_tokens_from_git_provider/_index.md>).
