---
id: "TOOLS/Databricks/MS_Learn/19_Apps/key_concepts/02_Template"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Key concepts in Databricks Apps - Template

[← App](<01_App.md>) · [System environment →](<03_System_environment.md>) · section 2/6 of [Key concepts in Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn about key concepts in Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An app template is a prebuilt scaffold that helps developers start building apps quickly using a supported framework. Each template includes a basic file structure, an `app.yaml` manifest, a `requirements.txt` file for Python apps, and sample source code.

The `app.yaml` file defines the command to run the app (for example, `streamlit run <app-name>` for a Streamlit app), sets up local environment variables, and declares any required resources.

- Use `requirements.txt` to list additional Python packages to install with `pip`, or use `pyproject.toml` for `uv`-based dependency management.
- Use `package.json` to list Node.js packages to install with `npm`.

These files supplement the default system environment and pre-installed packages. For more information, see [Databricks Apps environment](<../system_env.md>).

Developers can generate a new app from a template using the Azure Databricks UI or CLI.
