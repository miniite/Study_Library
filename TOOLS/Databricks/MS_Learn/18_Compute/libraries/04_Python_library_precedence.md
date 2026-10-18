---
id: "TOOLS/Databricks/MS_Learn/18_Compute/libraries/04_Python_library_precedence"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install libraries - Python library precedence

[← Python environment management](<03_Python_environment_management.md>) · [overview ↑](<_index.md>) · section 4/4 of [Install libraries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to make third-party or custom code available in Databricks using libraries. Learn about the different modes for installing libraries on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/](https://learn.microsoft.com/en-us/azure/databricks/libraries/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You might encounter a situation where you need to override the version for a built-in library, or have a custom library that conflicts in name with another library installed on the compute resource. When you run `import <library>`, the library with the high precedence is imported.

Important

Libraries stored in workspace files have different precedence depending on how they are added to the Python `sys.path`. A Databricks Git folder adds the current working directory to the path before all other libraries, while notebooks outside Git folders add the current working directory after other libraries are installed. If you manually append workspace directories to your path, these always have the lowest precedence.

The following list orders precedence from highest to lowest. In this list, a lower number means higher precedence.

1. Libraries in the current working directory (Git folders only).
2. Libraries in the Git folder root directory (Git folders only).
3. Notebook-scoped libraries (`%pip install` in notebooks).
4. Compute-scoped libraries (using the UI, CLI, or API).
5. Libraries included in Databricks Runtime.
   - Libraries installed with init scripts might resolve before or after built-in libraries, depending on how they are installed. Databricks does not recommend installing libraries with init scripts.
6. Libraries in the current working directory (not in Git folders).
7. Workspace files appended to the `sys.path`.
