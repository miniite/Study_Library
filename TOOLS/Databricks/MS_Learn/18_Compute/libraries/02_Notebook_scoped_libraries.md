---
id: "TOOLS/Databricks/MS_Learn/18_Compute/libraries/02_Notebook_scoped_libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install libraries - Notebook-scoped libraries

[← Compute-scoped libraries](<01_Compute_scoped_libraries.md>) · [Python environment management →](<03_Python_environment_management.md>) · section 2/4 of [Install libraries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to make third-party or custom code available in Databricks using libraries. Learn about the different modes for installing libraries on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/](https://learn.microsoft.com/en-us/azure/databricks/libraries/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Notebook-scoped libraries, available for Python and R, allow you to install libraries and create an environment scoped to a notebook session. These libraries do not affect other notebooks running on the same compute. Notebook-scoped libraries do not persist and must be re-installed for each session. Use notebook-scoped libraries when you need a custom environment for a specific notebook.

- [Notebook-scoped Python libraries](<../notebooks_python_libraries/_index.md>)
- [Notebook-scoped R libraries](<../notebooks_r_libraries.md>)

Note

JARs cannot be installed at the notebook level.

Important

Workspace libraries have been deprecated and should not be used. See [Workspace libraries (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/workspace-libraries). However, storing libraries as workspace files is distinct from workspace libraries and is still fully supported. You can install libraries stored as workspace files directly to compute or job tasks.
