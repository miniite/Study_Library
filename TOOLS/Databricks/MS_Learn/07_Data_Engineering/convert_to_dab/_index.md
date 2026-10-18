---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/convert_to_dab"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert a pipeline into a bundle project

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab)

<!-- explainer:start -->
> **From Microsoft Learn** - Convert an existing pipeline into a Declarative Automation Bundles project for easier portability, sharing, and automated deployment to target environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can convert an existing pipeline into a [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>) project. Bundles enable you to define and manage your Azure Databricks data processing configuration in a single, source-controlled YAML file that provides easier maintenance and enables automated deployment to target environments.

For a tutorial that uses `databricks pipelines` commands to create a pipelines project, then deploys and runs a pipeline, see [Develop pipelines with Declarative Automation Bundles](<../../23_Developers/pipelines_tutorial/_index.md>).

## Sections (read in order)

1. [Conversion process overview + Requirements](<01_Conversion_process_overview_Requir.md>)
2. [Step 1: Set up a folder for your bundle project](<02_Step_1_Set_up_a_folder_for_your_bu.md>)
3. [Step 2: Generate the pipeline configuration](<03_Step_2_Generate_the_pipeline_confi.md>)
4. [Step 3: Review the bundle project files](<04_Step_3_Review_the_bundle_project_f.md>)
5. [Step 4: Bind the bundle pipeline to your existing pipeline](<05_Step_4_Bind_the_bundle_pipeline_to.md>)
6. [Promote across environments with targets](<06_Promote_across_environments_with_t.md>)
7. [Set up CI/CD](<07_Set_up_CI_CD.md>)
