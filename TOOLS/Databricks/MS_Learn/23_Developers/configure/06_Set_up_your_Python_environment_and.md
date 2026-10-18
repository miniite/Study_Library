---
id: "TOOLS/Databricks/MS_Learn/23_Developers/configure/06_Set_up_your_Python_environment_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure your Databricks project - Set up your Python environment and Databricks Connect

[← Start an SSH tunnel](<05_Start_an_SSH_tunnel.md>) · [overview ↑](<_index.md>) · section 6/6 of [Configure your Databricks project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Get information about configuring your project to connect to Databricks using the Databricks IDE extension.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Python Environment** section of the **Configuration** view enables easy setup of your Python virtual development environment and installation of Databricks Connect for running and debugging code and notebook cells. Python virtual environments make sure that your project is using compatible versions of Python and Python packages.

The extension uses a cluster's Databricks Runtime version or a serverless environment version to build a local `.venv` whose Python version and package set match the runtime. This avoids the common problem where code works locally but fails on Azure Databricks because of Python or package version differences.

Automated setup requires [uv](https://docs.astral.sh/uv) to create and manage the virtual environment. When you start setup, the extension installs uv automatically if it isn't already available. If uv can't be installed automatically, setup stops and prompts you to [install uv](https://docs.astral.sh/uv/getting-started/installation/) manually, and then try again.

To automatically configure the Python *virtual environment* for your project, in the **Configuration** view of the extension:

1. Click the red **Set up Python environment**.
2. In the **Command Palette**, [select the compute](#cluster) that you want to match.

For an existing project, setup merges its changes into your `pyproject.toml` and writes a `pyproject.toml.bak` backup, so you can review or revert the changes. If you later switch compute, the extension detects the drift and offers to re-run setup to match the new runtime.

Alternatively, you can use the Databricks CLI [`databricks environments setup-local` command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/environments-commands#databricks-environments-setup-local) to set up a local environment. This requires uv on your `PATH`.

```bash
databricks environments setup-local --serverless-version 5
```

For projects that already use pip, Poetry, or conda, the extension shows a step-by-step **Python Environment** checklist instead of the automated uv setup. You can also point the extension at an existing Python interpreter by changing the active environment.

To change environments, click the gear icon (**Change virtual environment**) associated with **Active Environment**.

For information about running and debugging code and notebooks with Databricks Connect, see [Debug code using Databricks Connect for the Databricks IDE extension](<../databricks_connect.md>).
