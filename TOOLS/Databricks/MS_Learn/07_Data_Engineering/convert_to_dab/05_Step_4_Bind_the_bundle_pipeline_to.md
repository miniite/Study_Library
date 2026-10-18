---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/convert_to_dab/05_Step_4_Bind_the_bundle_pipeline_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert a pipeline into a bundle project - Step 4: Bind the bundle pipeline to your existing pipeline

[← Step 3: Review the bundle project files](<04_Step_3_Review_the_bundle_project_f.md>) · [Promote across environments with targets →](<06_Promote_across_environments_with_t.md>) · section 5/7 of [Convert a pipeline into a bundle project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Convert an existing pipeline into a Declarative Automation Bundles project for easier portability, sharing, and automated deployment to target environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab](https://learn.microsoft.com/en-us/azure/databricks/ldp/convert-to-dab); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must link, or *bind*, the pipeline definition in the bundle to your existing pipeline in order to keep it up to date as you make changes. To do this, run the Databricks CLI [bundle deployment bind command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#bind):

```bash
databricks bundle deployment bind <pipeline-name> <pipeline-ID> --profile <profile-name>
```

`<pipeline-name>` is the name of the pipeline. This name should be the same as the prefixed string value of the file name for the pipeline configuration in your new `resources` directory. For example, if you have a pipeline configuration file named `ingestion_data_pipeline.pipeline.yml` in your `resources` folder, then you must provide `ingestion_data_pipeline` as your pipeline name.

`<pipeline-ID>` is the ID for your pipeline. It is the same as the one you copied as part of the requirements for these instructions.

## Step 5: Deploy your pipeline using your new bundle

Now, deploy your pipeline bundle to your target workspace using the Databricks CLI [bundle deploy command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#deploy):

```bash
databricks bundle deploy --target <target-name> --profile <profile-name>
```

The `--target` flag is required and must be set to a string that matches a configured target workspace name, such as `development` or `production`.

If this command is successful, you now have your pipeline configuration in an external project that can be loaded into other workspaces and run, and easily shared with other Azure Databricks users in your account.
