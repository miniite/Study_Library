---
id: "TOOLS/Databricks/MS_Learn/23_Developers/library_dependencies/05_uv_and_pyproject_toml"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles library dependencies - uv and pyproject.toml

[← Maven package](<04_Maven_package.md>) · [overview ↑](<_index.md>) · section 5/5 of [Declarative Automation Bundles library dependencies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about adding library dependencies to your Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To include Python library dependencies using `uv`, specify them in the `pyproject.toml` file that is part of the bundle then define an environment dependency to include them. For more information about `uv`, see [Introduction to uv](https://docs.astral.sh/uv/).

For example, the following `pyproject.toml` file adds `numpy` as a dependency:

```
[project]
name = "test"
version = "0.0.1"
authors = [{ name = "someone@example.com" }]
requires-python = ">=3.10,<3.13"
dependencies = [
    # Any dependencies for jobs and pipelines in this project can be added here
    #
    # LIMITATION: for pipelines, dependencies are cached during development;
    # add dependencies to the 'environment' section of your pipeline.yml file instead

    "numpy==1.25.2"
]

[dependency-groups]
dev = [
    "pytest",
    "ruff",
    "databricks-dlt",
    "databricks-connect>=15.4,<15.5",
    "ipykernel",
]

[project.scripts]
main = "test.main:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.ruff]
line-length = 120
```

Now edit your bundle resource configuration to include every dependency defined in the `pyproject.toml` by adding an editable environment that points to the folder where `pyproject.toml` is deployed, such as in this example pipeline configuration:

```yaml
resources:
  pipelines:
    test_uv_etl:
      name: test_uv_etl
      catalog: ${var.catalog}
      schema: ${var.schema}
      serverless: true
      root_path: '../src/test_uv_etl'

      libraries:
        - glob:
            include: ../src/test_uv_etl/transformations/**

      environment:
        dependencies:
          - --editable ${workspace.file_path}
```

To build bundle artifacts using `uv`:

```yaml
# databricks.yml
...
artifacts:
  python_artifact:
    type: whl
    build: uv build --wheel
...
```
