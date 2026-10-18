---
id: "TOOLS/Databricks/MS_Learn/23_Developers/library_dependencies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles library dependencies

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about adding library dependencies to your Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes the syntax for declaring Declarative Automation Bundles library dependencies. Bundles enable programmatic management of Databricks resources. See [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

In addition to notebooks and source files, your jobs, pipelines, and other workloads will likely depend on libraries. Library dependencies are declared in your [bundle configuration files](<../settings_e2ab5f/_index.md>).

Bundles provide support for the following library dependencies:

- Python wheel file
- JAR file (Java or Scala)
- PyPI, Maven, or CRAN packages

For Python, you can also specify dependencies in a `pyproject.toml` file and include that in your bundle. See [uv and pyproject.toml](#uv).

Note

Whether a library is supported depends on the cluster configuration and the library source. For complete library support information, see [Install libraries](<../../18_Compute/libraries/_index.md>).

## Sections (read in order)

1. [Python wheel file](<01_Python_wheel_file.md>)
2. [JAR file (Java or Scala)](<02_JAR_file_Java_or_Scala.md>)
3. [PyPI package](<03_PyPI_package.md>)
4. [Maven package](<04_Maven_package.md>)
5. [uv and pyproject.toml](<05_uv_and_pyproject_toml.md>)
