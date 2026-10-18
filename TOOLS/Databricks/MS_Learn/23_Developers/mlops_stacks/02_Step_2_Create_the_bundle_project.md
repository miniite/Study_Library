---
id: "TOOLS/Databricks/MS_Learn/23_Developers/mlops_stacks/02_Step_2_Create_the_bundle_project"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/mlops-stacks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles for MLOps Stacks - Step 2: Create the bundle project

[← Requirements + Step 1: Set up authentication](<01_Requirements_Step_1_Set_up_authent.md>) · [overview ↑](<_index.md>) · section 2/2 of [Declarative Automation Bundles for MLOps Stacks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn about how to use Declarative Automation Bundles to work with MLOps Stacks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/mlops-stacks](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/mlops-stacks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Use [bundle templates](<../templates/_index.md>) to create your MLOps Stacks project's starter files. To do this, begin by running the following command:

   ```bash
   databricks bundle init mlops-stacks
   ```
2. Answer the on-screen prompts. For guidance on answering these prompts, see [Start a new project](https://github.com/databricks/mlops-stacks/blob/main/README.md#start-a-new-project) in the [Databricks MLOps Stacks](https://github.com/databricks/mlops-stacks) repository on GitHub.

   The first prompt offers the option of setting up the ML code components, the CI/CD components, or both. This option simplifies the initial setup as you can choose to create only those components that are immediately relevant. (To set up the other components, run the initialization command again.) Select one of the following:

   - `CICD_and_Project` (default) - Set up both ML code and CI/CD components.
   - `Project_Only` - Set up ML code components only. This option is for data scientists to get started.
   - `CICD_Only` - Set up CI/CD components only. This option is for ML engineers to set up infrastructure.

   After you answer all of the on-screen prompts, the template creates your MLOps Stacks project's starter files and adds them to your current working directory.
3. Customize your MLOps Stacks project's starter files as desired. To do this, follow the guidance in the following files within your new project:

   | Role | Goal | Docs |
   | --- | --- | --- |
   | First-time users of this repo | Understand the ML pipeline and code structure in this repo | `README.md` |
   | Data Scientist | Get started writing ML code for a brand new project | `<project-name>/README.md` |
   | Data Scientist | Update production ML code (for example, model training logic) for an existing project | `docs/ml-pull-request.md` |
   | Data Scientist | Modify production model ML resources (for example, model training or inference jobs) | `<project-name>/resources/README.md` |
   | MLOps / DevOps | Set up CI/CD for the current ML project | `docs/mlops-setup.md` |

   - For customizing experiments, the mappings within an experiment declaration correspond to the create experiment operation's request payload as defined in [POST /api/2.0/mlflow/experiments/create](https://docs.databricks.com/api/workspace/experiments/createexperiment) in the REST API reference, expressed in YAML format.
   - For customizing jobs, the mappings within a job declaration correspond to the create job operation's request payload as defined in [POST /api/2.1/jobs/create](https://docs.databricks.com/api/workspace/jobs/create) in the REST API reference, expressed in YAML format.

     Tip

     You can define, combine, and override the settings for new job clusters in bundles by using the techniques described in [Override with target settings](<../overrides/_index.md>).
   - For customizing models, the mappings within a model declaration correspond to the create Unity Catalog model operation's request payload as defined in [POST /api/2.1/unity-catalog/models](https://docs.databricks.com/api/workspace/registeredmodels/create) in the REST API reference, expressed in YAML format.
   - For customizing pipelines, the mappings within a pipeline declaration correspond to the create pipeline operation's request payload as defined in [POST /api/2.0/pipelines](https://docs.databricks.com/api/workspace/pipelines/create) in the REST API reference, expressed in YAML format.

## Step 3: Validate the bundle project

Check whether the bundle configuration is valid. To do this, run the Databricks CLI from the project's root, where the `databricks.yml` is located, as follows:

```bash
databricks bundle validate
```

If a summary of the bundle configuration is returned, then the validation succeeded. If any errors are returned, fix the errors, and then repeat this step.

## Step 4: Deploy the bundle

Deploy the project's resources and artifacts to the desired remote workspace. To do this, run the Databricks CLI from the project's root, where the `databricks.yml` is located, as follows:

```bash
databricks bundle deploy -t <target-name>
```

Replace `<target-name>` with the name of the desired target within the `databricks.yml` file, for example `dev`, `test`, `staging`, or `prod`.

## Step 5: Run the deployed bundle

The project's deployed jobs automatically run on their predefined schedules. To run a deployed job immediately, run the Databricks CLI from the project's root, where the `databricks.yml` is located, as follows:

```bash
databricks bundle run -t <target-name> <job-name>
```

- Replace `<target-name>` with the name of the desired target within the `databricks.yml` file where the job was deployed, for example `dev`, `test`, `staging`, or `prod`.
- Replace `<job-name>` with the name of the job in one of the `.yml` files within `<project-name>/databricks-resources`, for example `batch_inference_job`, `write_feature_table_job`, or `model_training_job`.

A link to the Azure Databricks job appears, which you can copy into your web browser to open the job within the Azure Databricks UI.

## Step 6: Delete the deployed bundle (optional)

To delete a deployed project's resources and artifacts if you no longer need them, run the Databricks CLI from the project's root, where the `databricks.yml` is located, as follows:

```bash
databricks bundle destroy -t <target-name>
```

Replace `<target-name>` with the name of the desired target within the `databricks.yml` file, for example `dev`, `test`, `staging`, or `prod`.

Answer the on-screen prompts to confirm the deletion of the previously deployed resources and artifacts.
