---
id: "TOOLS/Databricks/MS_Learn/18_Compute/notebooks_python_libraries/01_Manage_libraries_with_uv_commands"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook-scoped Python libraries - Manage libraries with `%uv` commands

[← overview](<_index.md>) · [Manage libraries with `%pip` commands →](<02_Manage_libraries_with_pip_commands.md>) · section 1/3 of [Notebook-scoped Python libraries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to manage Python packages and notebook-scoped libraries in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries](https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `%uv` magic command uses [uv](https://docs.astral.sh/uv/), a Python package and project manager. You can use `%uv` project commands to manage a project environment or `%uv pip` commands to manage notebook-scoped libraries.

### Create reproducible project environments with `%uv`

Note

`%uv` project commands require a serverless notebook running [environment version 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five) or above.

Use `%uv` project commands to manage dependencies and synchronize the project environment quickly and reproducibly. Databricks supports only the following project commands:

| Command | Description |
| --- | --- |
| `%uv init` | Generate `pyproject.toml`. |
| `%uv add <package>` | Add a dependency to `pyproject.toml` and update the project's lockfile and environment. |
| `%uv sync` | Update the project environment to match the dependencies in `pyproject.toml` and its lockfile. |

When you use [Shared Serverless for Git Folders](<../git_folder_serverless.md>), Databricks automatically recognizes the `pyproject.toml` file at the root of the Git folder. This file configures the shared environment for notebooks and files attached to the same compute resource.

For example, the following `pyproject.toml` specifies the `simplejson` dependency and serverless environment version 5:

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

After manually editing `pyproject.toml`, run `%uv sync` or click **Apply** at the top of the `pyproject.toml` Git folder editor to apply the changes to the shared environment. The **Apply** button appears only when you open `pyproject.toml` in the [Git folder editor](<../git_folder_serverless.md>).

For more information, see the uv documentation for [working on projects](https://docs.astral.sh/uv/guides/projects/) and the [uv command reference](https://docs.astral.sh/uv/reference/cli/).

### Faster installs with `%uv pip`

Note

`%uv pip` is only available on serverless notebooks running [environment version 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five) or above. Classic compute and earlier serverless environment versions don't support `%uv pip`.

The `%uv pip` magic command is a faster alternative to `%pip`. `%uv pip` is powered by the [uv](https://docs.astral.sh/uv/) package manager and shares the same notebook virtual environment as `%pip`, so packages installed with one tool are visible to the other.

`%uv pip` is faster than `%pip` for installs and read-only operations such as `list`. This makes it well suited for iteration on top of an environment specification.

`%uv pip` supports the standard `pip` subcommands: `install`, `uninstall`, `list`, `show`, `freeze`, `check`, and `tree`.

```python
%uv pip install simplejson
```

```python
%uv pip list
```

Other install patterns on this page (volumes, workspace files, requirements files, version control, private repositories) work with `%uv pip`. You can replace `%pip` with `%uv pip` in any of these examples.

#### `%uv pip` limitations

- `%uv pip uninstall` cannot fully remove libraries that are preinstalled on the serverless environment. Only the package metadata is removed. The underlying files remain on the file system, and the package is still importable.
- `%uv pip` does not check for dependency conflicts against preinstalled libraries.
- After running `%uv pip` commands, the notebook's **Environment** side panel may display some preinstalled libraries as user installed. This is a display issue and does not affect package functionality.
- `%uv pip` is intended for fast interactive iteration. To set up a reproducible environment for the notebook, add dependencies in the notebook's **Environment** side panel.
