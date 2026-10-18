---
id: "TOOLS/Databricks/MS_Learn/23_Developers/library_dependencies/03_PyPI_package"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles library dependencies - PyPI package

[← JAR file (Java or Scala)](<02_JAR_file_Java_or_Scala.md>) · [Maven package →](<04_Maven_package.md>) · section 3/5 of [Declarative Automation Bundles library dependencies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about adding library dependencies to your Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a PyPI package to a job task definition, in `libraries`, specify a `pypi` mapping for each PyPI package to be installed. For each mapping, specify the following:

- For `package`, specify the name of the PyPI package to install. An optional exact version specification is also supported.
- Optionally, for `repo`, specify the repository where the PyPI package can be found. If not specified, the default `pip` index is used ([https://pypi.org/simple/](https://pypi.org/simple)).

The following example shows how to install two PyPI packages.

- The first PyPI package uses the specified package version and the default `pip` index.
- The second PyPI package uses the specified package version and the explicitly specified `pip` index.

```yaml
resources:
  jobs:
    my_job:
      # ...
      tasks:
        - task_key: my_task
          # ...
          libraries:
            - pypi:
                package: wheel==0.41.2
            - pypi:
                package: numpy==1.25.2
                repo: https://pypi.org/simple/
```
