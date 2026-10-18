---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/64_pipeline_pipeline_libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - pipeline - pipeline.libraries

[← pipeline - pipeline.ingestion\_definition](<63_pipeline_pipeline_ingestion_defini.md>) · [pipeline - pipeline.notifications →](<65_pipeline_pipeline_notifications.md>) · section 64/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 64/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

Defines the list of libraries or code needed by this pipeline.

Each item in the list is a definition:

| Key | Type | Description |
| --- | --- | --- |
| `file` | Map | The path to a file that defines a pipeline and is stored in Databricks Repos. See [pipeline.libraries.file](#pipeline-libraries-file). |
| `glob` | Map | The unified field to include source code. Each entry can be a notebook path, a file path, or a folder path that ends `/**`. This field cannot be used together with `notebook` or `file`. See [pipeline.libraries.glob](#pipeline-libraries-glob). |
| `notebook` | Map | The path to a notebook that defines a pipeline and is stored in the Databricks workspace. See [pipeline.libraries.notebook](#pipeline-libraries-notebook). |
| `whl` | String | This field is deprecated |

#### pipeline.libraries.file

**`Type: Map`**

The path to a file that defines a pipeline and is stored in the Databricks Repos.

| Key | Type | Description |
| --- | --- | --- |
| `path` | String | The absolute path of the source code. |

#### pipeline.libraries.glob

**`Type: Map`**

The unified field to include source code. Each entry can be a notebook path, a file path, or a folder path that ends `/**`. This field cannot be used together with `notebook` or `file`.

| Key | Type | Description |
| --- | --- | --- |
| `include` | String | The source code to include for pipelines |

#### pipeline.libraries.notebook

**`Type: Map`**

The path to a notebook that defines a pipeline and is stored in the Databricks workspace.

| Key | Type | Description |
| --- | --- | --- |
| `path` | String | The absolute path of the source code. |
