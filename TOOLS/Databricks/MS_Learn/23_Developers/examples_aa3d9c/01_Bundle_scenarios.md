---
id: "TOOLS/Databricks/MS_Learn/23_Developers/examples_aa3d9c/01_Bundle_scenarios"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bundle configuration examples - Bundle scenarios

[← overview](<_index.md>) · [Dashboard configuration →](<02_Dashboard_configuration.md>) · section 1/4 of [Bundle configuration examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Find bundle configuration examples for common bundle use cases and features, including jobs and pipelines running on serverless.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains configuration examples that demonstrate using top-level bundle mappings. See [Configuration reference](<../reference_7081ff/_index.md>).

### Bundle that uploads a JAR file to Unity Catalog

You can specify Unity Catalog volumes as an artifact path so that all artifacts, such as JAR files and wheel files, are uploaded to Unity Catalog volumes. The following example bundle builds and uploads a JAR file to Unity Catalog. For information on the `artifact_path` mapping, see [workspace.artifact\_path](<../reference_7081ff/_index.md>). For information on `artifacts`, see [artifacts](<../reference_7081ff/01_artifacts.md#artifacts>).

```yaml
bundle:
  name: jar-bundle

workspace:
  host: https://myworkspace.cloud.databricks.com
  artifact_path: /Volumes/main/default/my_volume

artifacts:
  my_java_code:
    path: ./sample-java
    build: 'javac PrintArgs.java && jar cvfm PrintArgs.jar META-INF/MANIFEST.MF PrintArgs.class'
    files:
      - source: ./sample-java/PrintArgs.jar

resources:
  jobs:
    jar_job:
      name: 'Spark Jar Job'
      tasks:
        - task_key: SparkJarTask
          new_cluster:
            num_workers: 1
            spark_version: '14.3.x-scala2.12'
            node_type_id: 'i3.xlarge'
          spark_jar_task:
            main_class_name: PrintArgs
          libraries:
            - jar: ./sample-java/PrintArgs.jar
```
