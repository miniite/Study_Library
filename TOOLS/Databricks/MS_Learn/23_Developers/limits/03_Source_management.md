---
id: "TOOLS/Databricks/MS_Learn/23_Developers/limits/03_Source_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks Git folder limits and reference - Source management

[← Configuration](<02_Configuration.md>) · [Security, authentication, and tokens →](<04_Security_authentication_and_tokens.md>) · section 3/5 of [Azure Databricks Git folder limits and reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about size limits, supported features, security considerations, and CI/CD behavior for Databricks Git folders.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/limits](https://learn.microsoft.com/en-us/azure/databricks/repos/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A few operations work differently in Git folders than in a standard Git workflow, particularly around notebooks and branch deletion.

### Notebook dashboards and branch changes

Azure Databricks source format notebooks don't store dashboard information.

To preserve dashboards, change the notebook format to `.ipynb` (Jupyter format), which supports dashboard and visualization definitions by default. To preserve visualization data, commit the notebook with outputs.

See [Manage IPYNB notebook output commits](<../../20_Notebooks/notebook_format.md#manage-ipynb-output>).

### Branch merging support

Git folders support branch merging. You can also create a pull request and merge through your Git provider.

### Deleting branches

To delete a branch, you must work in your Git provider.

### Python dependency precedence

Python libraries in a Git folder take precedence over libraries stored elsewhere. For example, if a library is installed on your Databricks compute and a library with the same name exists in a Git folder, the Git folder library is imported. See [Python library precedence](<../../18_Compute/libraries/_index.md>).
