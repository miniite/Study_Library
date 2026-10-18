---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jobs_tutorial/03_Step_3_Explore_the_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop a job with Declarative Automation Bundles - Step 3: Explore the bundle

[← Step 2: Initialize the bundle](<02_Step_2_Initialize_the_bundle.md>) · [Step 5: Deploy the bundle to the remote workspace →](<04_Step_5_Deploy_the_bundle_to_the_re.md>) · section 3/5 of [Develop a job with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with jobs in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view the files that the template generated, switch to the root directory of your newly created bundle. Files of particular interest include the following:

- `databricks.yml`: This file specifies the bundle's programmatic name, includes references to the bundle's files, defines catalog and schema variables, and specifies settings for target workspaces.
- `resources/sample_job.job.yml`: This file specifies the job's settings, including a default notebook task. For information about job settings, see [job](<../resources/_index.md>).
- `src/`: This folder contains the job's source files.
- `src/sample_notebook.ipynb`: This notebook reads a sample table.
- `tests/`: This folder contains sample unit tests.
- `README.md`: This file contains additional information about getting started and using this bundle template.

Tip

You can define, combine, and override the settings for new job clusters in bundles by using the techniques described in [Override with target settings](<../overrides/_index.md>).

## Step 4: Validate the bundle configuration

Now check whether the bundle configuration is valid.

1. From the root directory, use the Databricks CLI to run the `bundle validate` command:

   ```bash
   databricks bundle validate
   ```
2. If a summary of the bundle configuration is returned, then the validation succeeded. If any errors are returned, fix the errors, and then repeat this step.
