---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/convert_to_dab/04_Step_3_Review_the_bundle_project_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert a pipeline into a bundle project - Step 3: Review the bundle project files

[← Step 2: Generate the pipeline configuration](<03_Step_2_Generate_the_pipeline_confi.md>) · [Step 4: Bind the bundle pipeline to your existing pipeline →](<05_Step_4_Bind_the_bundle_pipeline_to.md>) · section 4/7 of [Convert a pipeline into a bundle project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Convert an existing pipeline into a Declarative Automation Bundles project for easier portability, sharing, and automated deployment to target environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the `bundle generate` command completes, it will have created two new folders:

- `resources` is the project subdirectory that contains project configuration files.
- `src` is the project folder where source files, such as queries and notebooks, are stored.

The command also creates some additional files:

- `*.pipeline.yml` under the `resources` subdirectory. This file contains the specific configuration and settings for your pipeline.
- Source files such as SQL queries under the `src` subdirectory, copied from your existing pipeline.

```
├── databricks.yml                            # Project configuration file created with the bundle init command
├── resources/
│   └── {your-pipeline-name.pipeline}.yml     # Pipeline configuration
└── src/
    └── {source folders and files...}         # Your pipeline's declarative queries
```
