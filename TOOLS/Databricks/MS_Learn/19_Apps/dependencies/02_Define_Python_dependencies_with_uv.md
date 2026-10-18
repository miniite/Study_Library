---
id: "TOOLS/Databricks/MS_Learn/19_Apps/dependencies/02_Define_Python_dependencies_with_uv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies for a Databricks app - Define Python dependencies with `uv`

[← Define Python dependencies with `pip`](<01_Define_Python_dependencies_with_pi.md>) · [Define Node.js dependencies →](<03_Define_Node_js_dependencies.md>) · section 2/4 of [Manage dependencies for a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Manage Python and Node.js dependencies for a Databricks app with requirements.txt, pyproject.toml, or package.json, and override pre-installed libraries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your app uses `uv` for dependency management, define Python dependencies in a `pyproject.toml` file instead of `requirements.txt`. `uv`-based apps don't include pre-installed libraries, so you must declare all dependencies in your `pyproject.toml`. You can also specify any Python version using the `requires-python` field, unlike `pip`-based apps, which use Python 3.11.

The same applies to horizontally scaled apps that have opted out of pre-installed libraries. See [Opt out of pre-installed Python libraries for Databricks apps](<../preinstalled_libraries.md>).

During deployment, Databricks Apps selects an install strategy based on which files are present:

- If `requirements.txt` exists, the app uses `pip` to install dependencies, regardless of whether `pyproject.toml` is also present. `requirements.txt` always takes precedence.
- If `requirements.txt` doesn't exist and both `pyproject.toml` and `uv.lock` exist, the app uses `uv` to install dependencies from the lock file.

The `uv` installer creates and manages its own virtual environment, so you don't need to create a `.venv` directory.

The following example shows a minimal `pyproject.toml` for a Databricks app:

```toml
[project]
name = "my-app"
requires-python = ">=3.11"
dependencies = [
    "dash==2.10.0",
    "requests==2.31.0",
]
```

To use `uv`, you must include a `uv.lock` file alongside your `pyproject.toml`. Generate it by running `uv lock` locally and include it in your app directory.
