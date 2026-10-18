---
id: "TOOLS/Databricks/MS_Learn/23_Developers/migrate_resources/01_Generate_configuration_for_an_exis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing resources to a bundle - Generate configuration for an existing job or pipeline using the Databricks CLI

[← overview](<_index.md>) · [Retrieve an existing job definition using the UI →](<02_Retrieve_an_existing_job_definitio.md>) · section 1/5 of [Migrate existing resources to a bundle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to generate bundle resource configuration for an existing resource, such as a job or pipeline, add it to a bundle and bind to the existing resource in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To programmatically generate bundle configuration for an existing job or pipeline:

1. Retrieve the ID of the existing job or pipeline from the **Job details** or **Pipeline details** side panel for the job or pipeline in the UI. Alternatively, use the Databricks CLI `databricks jobs list` or `databricks pipelines list-pipelines` command.
2. Run the `bundle generate job` or `bundle generate pipeline` [Databricks CLI command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#generate), setting the job or pipeline ID:

   ```bash
   databricks bundle generate job --existing-job-id 6565621249
   ```

   ```bash
   databricks bundle generate pipeline --existing-pipeline-id 6565621249
   ```

   This command creates a bundle configuration file for the resource in the bundle's `resources` folder and downloads any referenced artifacts to the `src` folder.

You can also generate configuration for an existing dashboard. See [databricks bundle generate dashboard](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#generate-dashboard).

## Generate configuration for an existing Spark pipeline

To programmatically generate bundle configuration for a Spark Declarative Pipelines (SDP) project (it has a `spark-pipeline.yml` file):

1. Copy or move the entire Spark pipeline project to the `src` folder of your bundle.
2. Run the following command:

   ```bash
   databricks pipelines generate --existing-pipeline-dir src/my_pipeline
   ```

For more information, see [databricks pipelines generate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/pipelines-commands#databricks-pipelines-generate).
