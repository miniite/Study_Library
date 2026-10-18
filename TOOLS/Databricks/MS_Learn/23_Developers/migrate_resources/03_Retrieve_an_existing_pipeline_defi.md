---
id: "TOOLS/Databricks/MS_Learn/23_Developers/migrate_resources/03_Retrieve_an_existing_pipeline_defi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing resources to a bundle - Retrieve an existing pipeline definition using the UI

[← Retrieve an existing job definition using the UI](<02_Retrieve_an_existing_job_definitio.md>) · [Bind a resource to its remote counterpart →](<04_Bind_a_resource_to_its_remote_coun.md>) · section 3/5 of [Migrate existing resources to a bundle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to generate bundle resource configuration for an existing resource, such as a job or pipeline, add it to a bundle and bind to the existing resource in the workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/migrate-resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To retrieve the YAML representation of an existing pipeline definition from the Azure Databricks workspace UI:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Pipelines** filter.
3. Click the **Name** of your pipeline.
4. Next to the **Development** button, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>), and then click **View settings YAML**.
5. Copy the pipeline definition's YAML in the **Pipeline settings YAML** dialog to your local clipboard by clicking the copy icon.
6. Add the YAML that you copied to your bundle's `databricks.yml` file, or create a configuration file for your pipeline in the `resources` folder of your bundle project and reference it from your `databricks.yml` file. See [resources](<../reference_7081ff/08_resources.md#resources>).
7. Download and add any Python files and notebooks that are referenced to the bundle's project source. Typically bundle artifacts are located in the `src` directory in a bundle.

   Tip

   You can export an existing notebook from a Azure Databricks workspace into the `.ipynb` format by clicking **File > Export > IPython Notebook** from the Azure Databricks notebook user interface.

   After you add your notebooks, Python files, and other artifacts to the bundle, make sure that your pipeline definition properly references them. For example, for a notebook named `hello.ipynb` that is in the `src/` directory of the bundle:

   ```yaml
   resources:
     pipelines:
       hello_pipeline:
         name: hello_pipeline
         libraries:
           - notebook:
               path: ../src/hello.ipynb
   ```
