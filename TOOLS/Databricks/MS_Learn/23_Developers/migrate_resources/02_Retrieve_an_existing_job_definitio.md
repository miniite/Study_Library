---
id: "TOOLS/Databricks/MS_Learn/23_Developers/migrate_resources/02_Retrieve_an_existing_job_definitio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing resources to a bundle - Retrieve an existing job definition using the UI

[← Generate configuration for an existing job or pipeline using the Databricks CLI](<01_Generate_configuration_for_an_exis.md>) · [Retrieve an existing pipeline definition using the UI →](<03_Retrieve_an_existing_pipeline_defi.md>) · section 2/5 of [Migrate existing resources to a bundle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to generate bundle resource configuration for an existing resource, such as a job or pipeline, add it to a bundle and bind to the existing resource in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To retrieve the YAML representation of an existing job definition from the Azure Databricks workspace UI:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.
4. Next to the **Run now** button, click the kebab, and then click **Edit as YAML**.
5. Copy the YAML and add it to your bundle's `databricks.yml` file, or create a configuration file for your job in the `resources` directory of your bundle project and reference it from your `databricks.yml` file. See [resources](<../reference_7081ff/08_resources.md#resources>).
6. Download and add any Python files and notebooks that are referenced in the existing job to the bundle's project source. Typically bundle artifacts are located in the `src` directory in a bundle.

   Tip

   You can export an existing notebook from a Azure Databricks workspace into the `.ipynb` format by clicking **File > Export > IPython Notebook** from the Azure Databricks notebook user interface.

   After you add your notebooks, Python files, and other artifacts to the bundle, change the references to these files in your job definition to their local location. For example, if you had a `hello_job.job.yml` configuration file in the `resources` folder of your bundle, and you downloaded a notebook named `hello.ipynb` to the `src` folder of your bundle, the contents of the `hello_job.job.yml` file would be the following:

   ```yaml
   resources:
     jobs:
       hello_job:
         name: hello_job
         tasks:
           - task_key: hello_task
             notebook_task:
               notebook_path: ../src/hello.ipynb
   ```

For more information about viewing jobs as code in the UI, see [View jobs as code](<../../07_Data_Engineering/automate/_index.md>).
