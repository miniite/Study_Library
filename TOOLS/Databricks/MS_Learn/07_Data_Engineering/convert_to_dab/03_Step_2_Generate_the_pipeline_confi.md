---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/convert_to_dab/03_Step_2_Generate_the_pipeline_confi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert a pipeline into a bundle project - Step 2: Generate the pipeline configuration

[← Step 1: Set up a folder for your bundle project](<02_Step_1_Set_up_a_folder_for_your_bu.md>) · [Step 3: Review the bundle project files →](<04_Step_3_Review_the_bundle_project_f.md>) · section 3/7 of [Convert a pipeline into a bundle project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Convert an existing pipeline into a Declarative Automation Bundles project for easier portability, sharing, and automated deployment to target environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From this new directory in your cloned Git repository's folder tree, run the Databricks CLI [bundle generate command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#generate), providing the ID of your pipeline as `<pipeline-id>`:

```bash
databricks bundle generate pipeline --existing-pipeline-id <pipeline-id> --profile <profile-name>
```

When you run the `generate` command, it creates a bundle configuration file for your pipeline in the bundle's `resources` folder and downloads any referenced artifacts to the `src` folder. The `--profile` (or `-p` flag) is optional, but if you have a specific Databricks configuration profile (defined in your `.databrickscfg` file created when you installed the Databricks CLI) that you'd rather use instead of the default profile, provide it in this command. For information about Databricks configuration profiles, see [Azure Databricks configuration profiles](<../../23_Developers/config_profiles.md>).

Tip

If you have an existing Spark Declarative Pipelines (SDP) project (it has a `spark-pipeline.yml` file), you can copy that pipeline project to the `src` folder of the bundle, then use the `databricks pipelines generate` command to generate bundle configuration for it. See [databricks pipelines generate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/pipelines-commands#databricks-pipelines-generate).
