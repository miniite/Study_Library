---
id: "TOOLS/Databricks/MS_Learn/23_Developers/template_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/template-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a custom bundle template

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/template-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a custom bundle template that runs a job with a Python task on a cluster using a Docker container image.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/template-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/template-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you'll create a custom template for creating Declarative Automation Bundles that run a job with a Python task on a cluster using a specific Docker container image.

For information about custom bundle templates, see [Custom bundle templates](<templates/_index.md>).

## Requirements

- Install the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) version 0.218.0 or above. If you've already installed it, confirm the version is 0.218.0 or higher by running `databricks -version` from the command line.

## Define user prompt variables

First, define the `databricks bundle init` user prompt variables. From the command line:

1. Create an empty folder named `dab-container-template`:

   ```sh
   mkdir dab-container-template
   ```
2. In the folder's root, create a file named `databricks_template_schema.json`:

   ```sh
   cd dab-container-template
   touch databricks_template_schema.json
   ```
3. Add the following JSON to the `databricks_template_schema.json` file to define a user prompt for the bundle project name:

   ```json
   {
     "properties": {
       "project_name": {
         "type": "string",
         "default": "project_name",
         "description": "Project name",
         "order": 1
       }
     }
   }
   ```

## Create the bundle folder structure

Next, create a `template` folder to contain the folder structure for your generated bundles. The names of the subdirectories and files follow Go package template syntax.

This template creates the bundle project folder based on the project name prompt:

```sh
mkdir -p "template/{{.project_name}}"
```

Now create the subdirectories `resources` and `src` for bundle files:

```sh
mkdir -p "template/{{.project_name}}/resources"
mkdir -p "template/{{.project_name}}/src"
```

## Add YAML configuration templates

In the `template/{{.project_name}}` folder, create a file named `databricks.yml.tmpl`:

```sh
touch template/{{.project_name}}/databricks.yml.tmpl
```

Add the following YAML to `databricks.yml.tmpl`. This example uses [bundle template helpers](<templates/_index.md>).

```yaml
# This is a bundle definition for {{.project_name}}.
# See https://docs.databricks.com/dev-tools/bundles/index.html for documentation.
bundle:
  name: {{.project_name}}

include:
  - resources/*.yml

targets:
  # The 'dev' target, used for development purposes.
  # Whenever a developer deploys using 'dev', they get their own copy.
  dev:
    # We use 'mode: development' to make sure everything deployed to this target gets a prefix
    # like '[dev my_user_name]'. Setting this mode also disables any schedules and
    # automatic triggers for jobs and enables the 'development' mode for Lakeflow pipelines.
    mode: development
    default: true
    workspace:
      host: {{workspace_host}}

  # The 'prod' target, used for production deployment.
  prod:
    # For production deployments, there is only a single copy, so override the
    # workspace.root_path default of
    # /Workspace/Users/${workspace.current_user.userName}/.bundle/${bundle.target}/${bundle.name}
    # to a path that is not specific to the current user. Avoid /Shared, which is writable
    # by all workspace users.
    #
    # By making use of 'mode: production' we enable strict checks
    # to make sure we have correctly configured this target.
    mode: production
    workspace:
      host: {{workspace_host}}
      root_path: /Workspace/Production/.bundle/${bundle.name}
    {{- if not is_service_principal}}
    run_as:
      # This runs as {{user_name}} in production. Alternatively,
      # a service principal could be used here using service_principal_name
      # (see Databricks documentation).
      user_name: {{user_name}}
    {{end -}}
```

Create another YAML file named `{{.project_name}}_job.yml.tmpl` in the `template/{{.project_name}}/resources` folder. This new YAML file contains the job definition.

```sh
touch template/{{.project_name}}/resources/{{.project_name}}_job.yml.tmpl
```

Add the following YAML to this file to describe the template job, which contains a Python task to run on a job cluster using a specific Docker container image. This example uses a default Databricks base Docker container image, but you can specify your own custom image instead.

```yaml
# The main job for {{.project_name}}
resources:
  jobs:
    {{.project_name}}_job:
      name: {{.project_name}}_job
      tasks:
        - task_key: python_task
          job_cluster_key: job_cluster
          spark_python_task:
            python_file: ../src/task.py

      job_clusters:
        - job_cluster_key: job_cluster
          new_cluster:
            docker_image:
              url: databricksruntime/python:10.4-LTS
            node_type_id: i3.xlarge
            spark_version: 13.3.x-scala2.12
```

## Add files referenced in your configuration

Next, create the Python task file referenced by the job in the template:

```sh
touch template/{{.project_name}}/src/task.py
```

Now, add the following to `task.py`:

```python
print(f'Spark version{spark.version}')
```

## Verify the bundle template structure

Review the folder structure of your bundle template project. It should look like this:

```
dab-container-template
├── databricks_template_schema.json
└── template
    ├── {{.project_name}}
        ├── databricks.yml.tmpl
        ├── resources
        │   └── {{.project_name}}_job.yml.tmpl
        └── src
            └── task.py
```

## Test your template

Finally, test your bundle template. To generate a bundle based on your new custom template, use the `databricks bundle init` command, specifying the new template location. From your bundle projects root folder:

```sh
databricks bundle init dab-container-template
```

Tip

To make your custom template available to other users directly in the workspace, store it in a Git repository and configure a custom template folder. Users can then select it when they create a bundle in the workspace, without using the CLI. See [Configure a custom template folder in the workspace](<templates/_index.md>).

## Next steps

- Create a bundle that deploys a notebook to an Azure Databricks workspace and then runs that deployed notebook as an Azure Databricks job. See [Develop a job with Declarative Automation Bundles](<jobs_tutorial/_index.md>).
- Create a bundle that deploys a notebook to an Azure Databricks workspace and then runs that deployed notebook as an ETL pipeline. See [Develop pipelines with Declarative Automation Bundles](<pipelines_tutorial/_index.md>).
- Create a bundle that deploys and runs an MLOps Stack. See [Declarative Automation Bundles for MLOps Stacks](<mlops_stacks/_index.md>).
- Add a bundle to a CI/CD (continuous integration/continuous deployment) workflow in GitHub. See [GitHub Actions](<github/_index.md>).
- Make your custom template available to other users in the workspace by configuring a custom template folder. See [Configure a custom template folder in the workspace](<templates/_index.md>).

## Resources

- [Bundle examples repository in GitHub](https://github.com/databricks/bundle-examples)
