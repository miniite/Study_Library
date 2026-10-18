---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pipelines_tutorial/03_Step_3_Explore_the_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipelines with Declarative Automation Bundles - Step 3: Explore the bundle

[← Step 1: Set up authentication](<02_Step_1_Set_up_authentication.md>) · [Step 5: Deploy the pipeline to the remote workspace →](<04_Step_5_Deploy_the_pipeline_to_the.md>) · section 3/5 of [Develop pipelines with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view the files that the template generated, switch to the root directory of your newly created bundle. The following structure is created by default:

```
my_pipeline_project
├── databricks.yml
├── pyproject.toml
├── README.md
├── resources
│   ├── my_pipeline_project_etl.pipeline.yml
│   └── sample_job.job.yml
└── src
    └── my_pipeline_project_etl
        ├── explorations
        │   └── sample_exploration.ipynb
        ├── README.md
        └── transformations
            ├── sample_trips_my_pipeline_project.py
            └── sample_zones_my_pipeline_project.py
```

Files of particular interest include the following:

- `databricks.yml`: This file specifies the bundle's programmatic name, includes references to the bundle's files, defines catalog and schema variables, and specifies settings for target workspaces.
- `resources/sample_job.job.yml` and `resources/<project-name>_etl_pipeline.yml`: These files define the job that contains a pipeline refresh task, and the pipeline's settings. For information about pipeline settings, see [pipeline](<../resources/_index.md>).
- `src/`: This folder contains the sample pipeline's source files, explorations, and transformations.

  Tip

  If you add tests, use `pytest` to run them locally:

  ```bash
  uv run pytest
  ```
- `README.md`: This file contains additional information about getting started and using this bundle template.

## Step 4: Validate the bundle configuration

Now check whether the bundle configuration is valid.

1. From the root directory, use the Databricks CLI to run the `bundle validate` command:

   ```bash
   databricks bundle validate
   ```
2. If a summary of the bundle configuration is returned, then the validation succeeded. If any errors are returned, fix the errors, and then repeat this step.
