---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/source_controlled/03_Update_the_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a source-controlled pipeline - Update the pipeline

[← Explore the pipeline bundle](<02_Explore_the_pipeline_bundle.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create a source-controlled pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Source control a Lakeflow pipeline with Declarative Automation Bundles and Git folders to version, test, and deploy pipeline code and configuration together.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled](https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can update artifacts in your pipeline or add additional explorations and transformations, but then you will want to push those changes to GitHub. Click the ![Fork icon.](<../../_media/forkicon_046414_f5ae70.svg>) **Git** icon associated with the pipeline bundle or click the kebab for the folder then **Git...** to select which changes to push. See [Commit and push changes](<../../23_Developers/git_operations_with_repos/_index.md>).

![Push changes to Git](<../../_media/pipeline_source_controlled_git_deec2c_541b00.png>)

In addition, when you update pipeline configuration files or add or remove files from the bundle, these changes are not propagated to the target workspace until you explicitly deploy the bundle. See [Deploy bundles and run workflows from the workspace](<../../23_Developers/workspace_deploy.md>).

Note

Databricks recommends that you keep the default setup for source-controlled pipelines. The default setup is configured so that you do not need to edit the pipeline bundle YAML configuration when additional files are added through the UI.

![Update pipeline](<../../_media/pipeline_source_controlled_update_b98c93_3be6a0.png>)

## Add an existing pipeline to a bundle

To add an existing pipeline to a bundle, first create a bundle in the workspace, then add the pipeline YAML definition to the bundle, as described in the following pages:

- [Tutorial: Create and deploy a bundle in the workspace](<../../23_Developers/workspace_tutorial.md>)
- [Add an existing resource to a bundle](<../../23_Developers/workspace_author/_index.md>)

For information on how to migrate resources to a bundle using the Databricks CLI, see [Migrate existing resources to a bundle](<../../23_Developers/migrate_resources/_index.md>).

## Additional resources

For additional tutorials and reference material for pipelines, see [Spark Declarative Pipelines on Lakeflow](<../ldp.md>).
