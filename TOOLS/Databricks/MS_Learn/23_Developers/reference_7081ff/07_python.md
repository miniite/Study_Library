---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/07_python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - python

[← presets](<06_presets.md>) · [resources →](<08_resources.md>) · section 7/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Configures loading of Python code defined with [databricks-bundles package](https://pypi.org/project/databricks-bundles/). For more information, see [Bundle configuration in Python](<../python_f37fab/_index.md>).

*Moved from `experimental` in Databricks CLI version 0.275.0*

| Key | Type | Description |
| --- | --- | --- |
| `mutators` | Sequence | Mutators contains a list of fully qualified function paths to mutator functions, such as `[my_project.mutators:add_default_cluster]`. *Added in Databricks CLI version 0.238.0* |
| `resources` | Sequence | Resources contains a list of fully qualified function paths to load resources defined in Python code, such as `["my_project.resources:load_resources"]` *Added in Databricks CLI version 0.238.0* |
| `venv_path` | String | The path to the virtual environment. If enabled, Python code executes within this environment. If disabled, it defaults to using the Python interpreter available in the current shell. *Added in Databricks CLI version 0.238.0* |
