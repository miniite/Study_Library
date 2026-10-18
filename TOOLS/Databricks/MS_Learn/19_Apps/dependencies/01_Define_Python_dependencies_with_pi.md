---
id: "TOOLS/Databricks/MS_Learn/19_Apps/dependencies/01_Define_Python_dependencies_with_pi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies for a Databricks app - Define Python dependencies with `pip`

[← overview](<_index.md>) · [Define Python dependencies with `uv` →](<02_Define_Python_dependencies_with_uv.md>) · section 1/4 of [Manage dependencies for a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Manage Python and Node.js dependencies for a Databricks app with requirements.txt, pyproject.toml, or package.json, and override pre-installed libraries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apps that use `pip` come with a set of [pre-installed Python libraries](#installed-libraries). To define additional Python libraries, use a `requirements.txt` file. If any listed packages match pre-installed ones, the versions in your file override the defaults.

[Horizontally scaled apps](<../horizontal_scaling.md>) converted from standard apps can opt out of pre-installed libraries and run on a clean base OS image instead. See [Opt out of pre-installed Python libraries for Databricks apps](<../preinstalled_libraries.md>).

For example:

```
# Override default version of dash
dash==2.10.0

# Add additional libraries not pre-installed
requests==2.31.0
numpy==1.24.3

# Specify a compatible version range
scikit-learn>=1.2.0,<1.3.0
```

### Pre-installed Python libraries

`pip`-based apps include the following pre-installed Python libraries. You don't need to add them to your `requirements.txt` unless you require a different version.

| Library | Version |
| --- | --- |
| databricks-sql-connector | 3.4.0 |
| databricks-sdk | 0.33.0 |
| mlflow-skinny | 2.16.2 |
| gradio | 4.44.0 |
| streamlit | 1.38.0 |
| shiny | 1.1.0 |
| dash | 2.18.1 |
| flask | 3.0.3 |
| fastapi | 0.115.0 |
| uvicorn[standard] | 0.30.6 |
| gunicorn | 23.0.0 |
| huggingface-hub | 0.35.3 |
| dash-ag-grid | 31.2.0 |
| dash-mantine-components | 0.14.4 |
| dash-bootstrap-components | 1.6.0 |
| plotly | 5.24.1 |
| plotly-resampler | 0.10.0 |
