---
id: "TOOLS/Databricks/MS_Learn/23_Developers/library_dependencies/04_Maven_package"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles library dependencies - Maven package

[← PyPI package](<03_PyPI_package.md>) · [uv and pyproject.toml →](<05_uv_and_pyproject_toml.md>) · section 4/5 of [Declarative Automation Bundles library dependencies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about adding library dependencies to your Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a Maven package to a job task definition, in `libraries`, specify a `maven` mapping for each Maven package to be installed. For each mapping, specify the following:

- For `coordinates`, specify the Gradle-style Maven coordinates for the package.
- Optionally, for `repo`, specify the Maven repo to install the Maven package from. If omitted, both the Maven Central Repository and the Spark Packages Repository are searched.
- Optionally, for `exclusions`, specify any dependencies to explicitly exclude. See [Maven dependency exclusions](https://maven.apache.org/guides/introduction/introduction-to-optional-and-excludes-dependencies.html).

The following example shows how to install two Maven packages.

- The first Maven package uses the specified package coordinates and searches for this package in both the Maven Central Repository and the Spark Packages Repository.
- The second Maven package uses the specified package coordinates, searches for this package only in the Maven Central Repository, and does not include any of this package's dependencies that match the specified pattern.

```yaml
resources:
  jobs:
    my_job:
      # ...
      tasks:
        - task_key: my_task
          # ...
          libraries:
            - maven:
                coordinates: com.databricks:databricks-sdk-java:0.8.1
            - maven:
                coordinates: com.databricks:databricks-dbutils-scala_2.13:0.1.4
                repo: https://mvnrepository.com/
                exclusions:
                  - org.scala-lang:scala-library:2.13.0-RC*
```

## Python requirements.txt

Note

`uv` is the recommended method for managing Python library dependencies. See [uv and pyproject.toml](#uv).

Python library dependencies can also be specified in a `requirements*.txt` file that is included as part of the job task definition. The path to the file can be a local path, a workspace path, or Unity Catalog volume path.

```yaml
resources:
  jobs:
    my_job:
      # ...
      tasks:
        - task_key: my_task
          # ...
          libraries:
            - requirements: ./local/path/requirements.txt
```
