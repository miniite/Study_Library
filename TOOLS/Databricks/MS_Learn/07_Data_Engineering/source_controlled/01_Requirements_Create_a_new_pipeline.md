---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/source_controlled/01_Requirements_Create_a_new_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a source-controlled pipeline - Requirements + Create a new pipeline in a bundle

[← overview](<_index.md>) · [Explore the pipeline bundle →](<02_Explore_the_pipeline_bundle.md>) · section 1/3 of [Create a source-controlled pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Source control a Lakeflow pipeline with Declarative Automation Bundles and Git folders to version, test, and deploy pipeline code and configuration together.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled](https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To create a source-controlled pipeline, you must already have:

- A Git folder created in your workspace and configured. A Git folder allows individual users to author and test changes before committing them to a Git repository. See [Azure Databricks Git folders](<../../23_Developers/repos.md>).
- The Lakeflow Pipelines Editor. See [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<../multi_file_editor/_index.md>) for more information.
- For the full set of privileges required to create, run, refresh, and view pipelines and their output, see [Manage identities, permissions, and privileges for pipelines](<../privileges.md>).

Note

Databricks recommends creating a pipeline that is source-controlled from the start. Alternatively, you can add an existing pipeline to a bundle that is already source-controlled. See [Migrate existing resources to a bundle](<../../23_Developers/migrate_resources/_index.md>).

To create a new source-controlled pipeline:

1. At the top of the sidebar, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** and then select ![Pipeline icon.](<../../_media/pipelineicon_2221aa_c2cb8b.svg>) **ETL pipeline**.
2. Make any changes that you want to the pipeline name or schema. See [Create a new ETL pipeline](<../multi_file_editor/_index.md>).
3. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu (to the right of the ![Code icon.](<../../_media/codeicon_10f426_d14f24.svg>) **Use sample code** button) and select ![Pipeline cube icon.](<../../_media/pipelinecubeicon_7a99ca_efdfd6.svg>) **Set up as source-controlled**.
4. Click **Create new project**, then select a Git folder where you want to put your code and configuration:

   ![New project](<../../_media/pipeline_source_controlled_create_39f989_dfc2d7.png>)
5. Click **Next**.
6. Enter the following in the **Create an asset bundle** dialog:

   - **Bundle name**: The name of the bundle.
   - **Initial catalog**: The name of the catalog that contains the schema to use.
   - **Use a personal schema**: Leave this box checked if you want to isolate edits to a personal schema, so that when users in your organization collaborate on the same project you don't overwrite each other’s changes in dev.
   - **Initial language**: The initial language to use for the project's sample pipeline files, either Python or SQL.

   ![New bundle](<../../_media/pipeline_source_controlled_create_bundle_df3252.png>)
7. Click **Create and deploy**. A bundle with a pipeline is created in the Git folder.
