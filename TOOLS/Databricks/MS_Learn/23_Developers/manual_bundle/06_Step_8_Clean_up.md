---
id: "TOOLS/Databricks/MS_Learn/23_Developers/manual_bundle/06_Step_8_Clean_up"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a bundle manually - Step 8: Clean up

[← Step 6: Deploy the local project to the remote workspace](<05_Step_6_Deploy_the_local_project_to.md>) · [overview ↑](<_index.md>) · section 6/6 of [Create a bundle manually](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Create a bundle from scratch.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/manual-bundle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you delete the two deployed notebooks and the job from your workspace.

1. Use the Databricks CLI to run the `bundle destroy` command, as follows:

   ```bash
   databricks bundle destroy
   ```
2. Confirm the job deletion request: When prompted to permanently destroy resources, type `y` and press `Enter`.
3. Confirm the notebooks deletion request: When prompted to permanently destroy the previously deployed folder and all of its files, type `y` and press `Enter`.

Running the `bundle destroy` command deletes only the deployed job and the folder containing the two deployed notebooks. This command does not delete any side effects, such as the `babynames.csv` file that the first notebook created. To delete the `babybnames.csv` file, do the following:

1. In the sidebar of your Azure Databricks workspace, click **Catalog**.
2. Click **Browse DBFS**.
3. Click the **FileStore** folder.
4. Click the dropdown arrow next to **babynames.csv**, and click **Delete**.
5. If you also want to delete the bundle from your development machine, you can now delete the local directory from Step 1.

## Next steps

- Modify the job configuration to run on serverless compute. See [Job that uses serverless compute](<../examples_aa3d9c/03_Job_configuration.md#job-that-uses-serverless-compute>).
- Enable dynamic retrieval of values using custom variables. See [Custom variables](<../variables/02_Custom_variables.md#custom-variables>).
- Override settings for specific deployment targets. See [Override with target settings](<../overrides/_index.md>).
