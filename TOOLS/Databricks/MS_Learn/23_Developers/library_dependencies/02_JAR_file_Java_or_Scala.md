---
id: "TOOLS/Databricks/MS_Learn/23_Developers/library_dependencies/02_JAR_file_Java_or_Scala"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles library dependencies - JAR file (Java or Scala)

[← Python wheel file](<01_Python_wheel_file.md>) · [PyPI package →](<03_PyPI_package.md>) · section 2/5 of [Declarative Automation Bundles library dependencies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about adding library dependencies to your Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/library-dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a JAR file to a job task, in `libraries` specify a `jar` mapping for each library to be installed. You can install a JAR from Unity Catalog volumes, cloud object storage, or a local file path.

Important

Libraries can be installed from DBFS when using Databricks Runtime 14.3 LTS and below. However, any workspace user can modify library files stored in DBFS. To improve the security of libraries in a Azure Databricks workspace, storing library files in the DBFS root is deprecated and disabled by default in Databricks Runtime 15.1 and above. See [Storing libraries in DBFS root is deprecated and disabled by default](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/15.1#libraries-dbfs-deprecation).

Instead, Databricks [recommends](<../../18_Compute/libraries/_index.md>) uploading all libraries, including Python libraries, JAR files, and Spark connectors, to workspace files or Unity Catalog volumes, or using library package repositories. If your workload does not support these patterns, you can also use libraries stored in cloud object storage.

The following example shows how to install a JAR file that was previously uploaded to the volume named `my-volume` in the Azure Databricks workspace.

```yaml
resources:
  jobs:
    my_job:
      # ...
      tasks:
        - task_key: my_task
          # ...
          libraries:
            - jar: /Volumes/main/default/my-volume/my-java-library-1.0.jar
```

For example configuration that builds and deploys the JAR, see [Bundle that uploads a JAR file to Unity Catalog](<../examples_aa3d9c/_index.md>). For a tutorial that creates a bundle project that builds and deploys a Scala JAR, see [Build a Scala JAR using Declarative Automation Bundles](<../scala_jar.md>).
