---
id: "TOOLS/Databricks/MS_Learn/23_Developers/work_tasks/03_Step_2_Populate_the_bundle_configu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Declarative Automation Bundles - Step 2: Populate the bundle configuration files

[← Step 1: Create a bundle](<02_Step_1_Create_a_bundle.md>) · [Step 4: Deploy the bundle →](<04_Step_4_Deploy_the_bundle.md>) · section 3/6 of [Develop Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about the steps for creating and managing Declarative Automation Bundles. Bundles enable programmatic management of Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bundle configuration files define your Azure Databricks workflows by specifying settings such as workspace details, artifact names, file locations, job details, and pipeline details. Typically bundle configuration also contains development, staging, and production deployment targets. For complete bundle configuration reference, see [Configuration reference](<../reference_7081ff/_index.md>).

You can use the `bundle generate` command to autogenerate bundle configuration for an existing resource in the workspace, then use `bundle deployment bind` to link the bundle configuration to the resource in the workspace to keep them in sync. See [databricks bundle generate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#generate) and [databricks bundle deployment bind](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#bind).

## Step 3: Validate the bundle configuration files

Before you deploy artifacts or run a job or pipeline, you should verify that definitions in your bundle configuration files are valid. To do this, run the `bundle validate` command from the bundle project root directory. See [databricks bundle validate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#validate).

```bash
databricks bundle validate
```

If the validation is successful, a summary of the bundle identity and a confirmation message is returned. To output the schema, use the `databricks bundle schema` command. See [databricks bundle schema](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands#schema).
