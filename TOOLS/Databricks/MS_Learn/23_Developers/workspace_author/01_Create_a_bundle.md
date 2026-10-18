---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_author/01_Create_a_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author bundles in the workspace - Create a bundle

[← overview](<_index.md>) · [Add new files to a bundle →](<02_Add_new_files_to_a_bundle.md>) · section 1/4 of [Author bundles in the workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to author Declarative Automation Bundles in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/workspace-author); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a bundle in the Databricks workspace:

1. Navigate to the Git folder where you want to create your bundle.
2. Click the **Create** button, then click **Bundle**. Alternatively, right click on the Git folder or its associated kebab in the workspace tree and click **Create** > **Bundle**:

   ![Create a bundle](<../../_media/create_7b2b9a_fd65b7.png>)
3. In the **Create a bundle** dialog, give the bundle a name, such as *totally-awesome-bundle*. The bundle name can only contain letters, numbers, dashes, and underscores.
4. For **Template**, choose whether you want to create a bundle using a custom template, an empty bundle, a bundle that runs a sample Python notebook, or a bundle that runs SQL. If you have the [Lakeflow Pipelines Editor](<../../07_Data_Engineering/multi_file_editor/_index.md>) enabled, you will also see an option to create an ETL pipeline project. Any [custom templates](<../templates/_index.md>) configured in the workspace, will also be available.

   ![Create new bundle dialog](<../../_media/create_dialog_b98c75_8f2521.png>)
5. Some templates require additional configuration. Click **Next** to finish configuring the project.

   | Template | Configuration options |
   | --- | --- |
   | Lakeflow pipelines | - Default catalog to use for the pipeline data - Use personal schema (recommended) for each user collaborating on this bundle - Initial language for the code files in the pipeline |
   | Default Python | - Include a sample notebook - Include a sample pipeline - Include a sample Python package - Use serverless compute |
   | Default SQL | - SQL warehouse path - Initial catalog - Use personal schema - Initial schema during development |
6. Click **Create and deploy**.

This creates an initial bundle in the Git folder, which includes the files for the project template that you selected, a `.gitignore` Git configuration file, and the required Declarative Automation Bundles `databricks.yml` file. The `databricks.yml` file contains the main configuration for the bundle. For details, see [Declarative Automation Bundles configuration](<../settings_e2ab5f/_index.md>).

![New bundle](<../../_media/new_bundle_ff4958_40c219.png>)

Any changes made to the files within the bundle can be synced with the remote repository associated with the Git folder. A Git folder can contain many bundles.
