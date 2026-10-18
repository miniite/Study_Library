---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/convert_to_dab/01_Conversion_process_overview_Requir"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert a pipeline into a bundle project - Conversion process overview + Requirements

[← overview](<_index.md>) · [Step 1: Set up a folder for your bundle project →](<02_Step_1_Set_up_a_folder_for_your_bu.md>) · section 1/7 of [Convert a pipeline into a bundle project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Convert an existing pipeline into a Declarative Automation Bundles project for easier portability, sharing, and automated deployment to target environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Conversion process overview

![Diagram showing the specific steps in converting an existing pipeline to a bundle](<../../_media/convert_dlt_pipeline_dabs_process_2b72e1_43a9ec.png>)

The steps you take to convert an existing pipeline to a bundle are:

1. Make sure you have access to a previously configured pipeline you want to convert to a bundle.
2. Create or prepare a folder (preferably in a source-controlled hierarchy) to store the bundle.
3. Generate a configuration for the bundle from the existing pipeline, using the Databricks CLI.
4. Review the generated bundle configuration to ensure it is complete.
5. Link the bundle to the original pipeline.
6. Deploy the pipeline to a target workspace using the bundle config.

Before you start, you must have:

- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) installed on your local development machine. Databricks CLI version 0.218.0 or above is required to use Declarative Automation Bundles.
- The ID of an existing declarative pipeline you will manage with a bundle. To learn how you obtain this ID, see [Get an existing pipeline definition using the UI](<../../23_Developers/migrate_resources/_index.md>).
- Authorization for the Azure Databricks workspace where the existing pipeline runs. To configure authentication and authorization for your Databricks CLI calls, see [Authorize access to Azure Databricks resources](<../../23_Developers/auth.md>).
- For the full set of privileges required to create, run, refresh, and view pipelines and their output, see [Manage identities, permissions, and privileges for pipelines](<../privileges.md>).
