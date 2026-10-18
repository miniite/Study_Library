---
id: "TOOLS/Databricks/MS_Learn/19_Apps/dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies for a Databricks app

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage Python and Node.js dependencies for a Databricks app with requirements.txt, pyproject.toml, or package.json, and override pre-installed libraries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Databricks app can include Python dependencies, Node.js dependencies, or both. You declare dependencies in language-specific files that Azure Databricks installs when you deploy the app:

- Use a `requirements.txt` file for **Python** packages installed with `pip`. See [Define Python dependencies with `pip`](#python-dependencies).
- Use a `pyproject.toml` file for **Python** packages installed with `uv`. See [Define Python dependencies with `uv`](#uv-dependencies).
- Use a `package.json` file for **Node.js** packages installed with `npm` or `pnpm`. See [Define Node.js dependencies](#node-dependencies).

## Sections (read in order)

1. [Define Python dependencies with `pip`](<01_Define_Python_dependencies_with_pi.md>)
2. [Define Python dependencies with `uv`](<02_Define_Python_dependencies_with_uv.md>)
3. [Define Node.js dependencies](<03_Define_Node_js_dependencies.md>)
4. [Dependency installation and management](<04_Dependency_installation_and_manage.md>)
