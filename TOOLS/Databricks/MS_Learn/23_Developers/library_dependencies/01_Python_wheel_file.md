---
id: "TOOLS/Databricks/MS_Learn/23_Developers/library_dependencies/01_Python_wheel_file"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles library dependencies - Python wheel file

[← overview](<_index.md>) · [JAR file (Java or Scala) →](<02_JAR_file_Java_or_Scala.md>) · section 1/5 of [Declarative Automation Bundles library dependencies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about adding library dependencies to your Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a Python wheel file to a job task, in `libraries` specify a `whl` mapping for each library to be installed. You can install a wheel file from workspace files, Unity Catalog volumes, cloud object storage, or a local file path.

Important

Libraries can be installed from DBFS when using Databricks Runtime 14.3 LTS and below. However, any workspace user can modify library files stored in DBFS. To improve the security of libraries in a Azure Databricks workspace, storing library files in the DBFS root is deprecated and disabled by default in Databricks Runtime 15.1 and above. See [Storing libraries in DBFS root is deprecated and disabled by default](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/15.1#libraries-dbfs-deprecation).

Instead, Databricks [recommends](<../../18_Compute/libraries/_index.md>) uploading all libraries, including Python libraries, JAR files, and Spark connectors, to workspace files or Unity Catalog volumes, or using library package repositories. If your workload does not support these patterns, you can also use libraries stored in cloud object storage.

The following example shows how to install three Python wheel files for a job task.

- The first Python wheel file was either previously uploaded to the Azure Databricks workspace or added as an `include` item in the `sync` [mapping](<../reference_7081ff/11_sync.md#sync>), and is in the same local folder as the bundle configuration file.
- The second Python wheel file is in the specified workspace files location in the Azure Databricks workspace.
- The third Python wheel file was previously uploaded to the volume named `my-volume` in the Azure Databricks workspace.

```yaml
resources:
  jobs:
    my_job:
      # ...
      tasks:
        - task_key: my_task
          # ...
          libraries:
            - whl: ./my-wheel-0.1.0.whl
            - whl: /Workspace/Shared/Libraries/my-wheel-0.0.1-py3-none-any.whl
            - whl: /Volumes/main/default/my-volume/my-wheel-0.1.0.whl
```
