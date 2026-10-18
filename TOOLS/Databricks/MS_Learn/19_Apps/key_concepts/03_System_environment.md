---
id: "TOOLS/Databricks/MS_Learn/19_Apps/key_concepts/03_System_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Key concepts in Databricks Apps - System environment

[← Template](<02_Template.md>) · [App resources →](<04_App_resources.md>) · section 3/6 of [Key concepts in Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about key concepts in Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/key-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps run in a pre-configured system environment managed by Azure Databricks. For details, see [Databricks Apps environment](<../system_env.md>).

Each app has its own isolated environment to prevent dependency conflicts. To ensure consistency, define required packages and their versions in the appropriate file for your app:

- For **Python**, use `requirements.txt` or `pyproject.toml`.
- For **Node.js**, use `package.json`.

For hybrid deployments, you'll likely have both files.

During deployment, Azure Databricks installs these dependencies into the app’s isolated runtime environment. If you include a package that is already pre-installed, the specified version overrides the default.

See [Manage dependencies for a Databricks app](<../dependencies/_index.md>) for more details.
