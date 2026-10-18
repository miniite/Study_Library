---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/convert_to_dab/02_Step_1_Set_up_a_folder_for_your_bu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert a pipeline into a bundle project - Step 1: Set up a folder for your bundle project

[← Conversion process overview + Requirements](<01_Conversion_process_overview_Requir.md>) · [Step 2: Generate the pipeline configuration →](<03_Step_2_Generate_the_pipeline_confi.md>) · section 2/7 of [Convert a pipeline into a bundle project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Convert an existing pipeline into a Declarative Automation Bundles project for easier portability, sharing, and automated deployment to target environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must have access to a Git repository that is configured in Azure Databricks as a Git folder. You will create your bundle project in this repository, which will apply source control and make it available to other collaborators through a Git folder in the corresponding Azure Databricks workspace. (For more details on Git folders, see [Azure Databricks Git folders](<../../23_Developers/repos.md>).)

1. Go to the root of the cloned Git repository on your local machine.
2. At an appropriate place in the folder hierarchy, create a folder specifically for your bundle project. For example:

   ```bash
   mkdir -p ~/source/my-pipelines/ingestion/events/my-bundle
   ```
3. Change your current working directory to this new folder. For example:

   ```bash
   cd ~/source/my-pipelines/ingestion/events/my-bundle
   ```
4. Initialize a new bundle by running:

   ```bash
   databricks bundle init
   ```

   Answer the prompts. Once it completes, you will have a project configuration file named `databricks.yml` in the new home folder for your project. This file is required for deploying your pipeline from the command line. For more details on this configuration file, see [Declarative Automation Bundles configuration](<../../23_Developers/settings_e2ab5f/_index.md>).
