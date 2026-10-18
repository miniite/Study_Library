---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/source_controlled/02_Explore_the_pipeline_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a source-controlled pipeline - Explore the pipeline bundle

[← Requirements + Create a new pipeline in a bundle](<01_Requirements_Create_a_new_pipeline.md>) · [Update the pipeline →](<03_Update_the_pipeline.md>) · section 2/3 of [Create a source-controlled pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Source control a Lakeflow pipeline with Declarative Automation Bundles and Git folders to version, test, and deploy pipeline code and configuration together.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled](https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Next, explore the pipeline bundle that was created.

The bundle, which is in the Git folder, contains bundle system files and the `databricks.yml` file, which defines variables, target workspace URLs and permissions, and other settings for the bundle. Because `databricks.yml` lives in the bundle root (the parent of the pipeline root), switch to the **All files** tab in the pipeline asset browser to see it. The `resources` folder of a bundle is where definitions for resources such as pipelines and jobs are contained.

![Bundle in a Git folder](<../../_media/pipeline_source_controlled_bundle_111d0d_66fa1a.png>)

Open the `resources` folder, then click the pipeline editor button to view the source-controlled pipeline:

![Open pipeline editor](<../../_media/pipeline_source_controlled_editor_0c919e_79be50.png>)

![Bundle with pipeline tree](<../../_media/pipeline_source_controlled_tree_288109_262fbc.png>)

The sample pipeline bundle includes the following files:

- A sample exploration notebook
- Two sample code files that do transformations on tables
- A sample code file that contains a utility function
- A job configuration YAML file that defines the job in the bundle that runs the pipeline
- A pipeline configuration YAML file that defines the pipeline

  Important

  You must edit this file to permanently persist any configuration changes to the pipeline, including changes made through the UI, otherwise UI changes are overridden when the bundle is redeployed. For example, to set a different default catalog for the pipeline, edit the `catalog` field in this configuration file.
- A README file with additional details about the sample pipeline bundle and instructions on how to run the pipeline

For information about pipeline files, see [Pipeline asset browser](<../multi_file_editor/_index.md>).

For more information about authoring and deploying changes to the pipeline bundle, see [Author bundles in the workspace](<../../23_Developers/workspace_author/_index.md>) and [Deploy bundles and run workflows from the workspace](<../../23_Developers/workspace_deploy.md>).

## Run the pipeline

You can run either individual transformations or the entire source-controlled pipeline:

- To run and preview a single transformation in the pipeline, select the transformation file in the workspace browser tree to open it in the file editor. At the top of the file in the editor, click the **Run file** play button.
- To run all transformations in the pipeline, click the **Run pipeline** button in the upper right of the Databricks workspace.

For more information about running pipelines, see [Run pipeline code](<../multi_file_editor/_index.md>).
