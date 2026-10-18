---
id: "TOOLS/Databricks/MS_Learn/18_Compute/libraries/03_Python_environment_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install libraries - Python environment management

[← Notebook-scoped libraries](<02_Notebook_scoped_libraries.md>) · [Python library precedence →](<04_Python_library_precedence.md>) · section 3/4 of [Install libraries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to make third-party or custom code available in Databricks using libraries. Learn about the different modes for installing libraries on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/](https://learn.microsoft.com/en-us/azure/databricks/libraries/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table provides an overview of options you can use to install Python libraries in Azure Databricks.

Note

- [Custom containers](<../custom_containers/_index.md>) that use a conda-based environment are not compatible with [notebook-scoped libraries](<../notebooks_python_libraries/_index.md>) and with [compute libraries](<../cluster_libraries.md>) in Databricks Runtime 10.4 LTS and above. Instead, Azure Databricks recommends installing libraries directly in the image or using init scripts. To continue using compute libraries in those scenarios, you can set the [Spark configuration](<../configure/10_Advanced_settings.md#spark-configuration>) `spark.databricks.driverNfs.clusterWidePythonLibsEnabled` to `false`. Support for the Spark configuration will be removed on or after December 31, 2021.

| Python package source | [Notebook-scoped libraries with %pip](<../notebooks_python_libraries/_index.md>) | [Notebook-scoped libraries with base environment YAML file](<../dependencies/_index.md>) | [Compute-scoped libraries](<../cluster_libraries.md>) | [Job libraries](https://docs.databricks.com/api/workspace/libraries) with [Jobs API](https://docs.databricks.com/api/workspace/jobs) |
| --- | --- | --- | --- | --- |
| PyPI | Use `%pip install`. See [example](<../notebooks_python_libraries/_index.md>). | Add a PyPI package name to a base environment YAML file. See [example](<../dependencies/_index.md>). | Select [PyPI as the source](<../package_repositories.md#pypi-libraries>). | Add a new `pypi` object to the job libraries and specify the `package` field. |
| Private PyPI mirror, such as Nexus or Artifactory | Use `%pip install` with the `--index-url` option. [Secret management](<../../26_Security_compliance/secrets/_index.md>) is available. See [example](<../notebooks_python_libraries/_index.md>). | Add the `-–index-url` to a base environment YAML file. [Secret management](<../../26_Security_compliance/secrets/_index.md>) is available. See [example](<../dependencies/_index.md>). | Not supported. | Not supported. |
| VCS, such as GitHub, with raw source | Use `%pip install` and specify the repository URL as the package name. See [example](<../notebooks_python_libraries/_index.md>). | Add a repository URL as a package name to a base environment YAML file. See [example](<../dependencies/_index.md>). | Select [PyPI as the source](<../package_repositories.md#pypi-libraries>) and specify the repository URL as the package name. | Add a new `pypi` object to the job libraries and specify the repository URL as the `package` field. |
| Private VCS with raw source | Use `%pip install` and specify the repository URL with basic authentication as the package name. [Secret management](<../../26_Security_compliance/secrets/_index.md>) is available. See [example](<../notebooks_python_libraries/_index.md>). | Add a repository with basic authentication as the package name to a base environment YAML file. See [example](<../notebooks_python_libraries/_index.md>). | Not supported. | Not supported. |
| File path | Use `%pip install`. See [example](<../notebooks_python_libraries/_index.md>). | Add a file path as a package name to a base environment YAML file. See [example](<../dependencies/_index.md>). | Select **File path/ADLS** as the source. | Add a new `egg` or `whl` object to the job libraries and specify the file path as the `package` field. |
| Azure Data Lake Storage | Use `%pip install` together with a pre-signed URL. Paths with the Azure Data Lake Storage protocol `abfss://` are not supported. | Add a pre-signed URL as a package name to a base environment YAML file. Paths with the Azure Data Lake Storage protocol `abfss://` are not supported. | Select **File path/ADLS** as the source. | Add a new `egg` or `whl` object to the job libraries and specify the Azure Data Lake Storage path as the `package` field. |
