---
id: "TOOLS/Databricks/MS_Learn/23_Developers/github/03_Run_a_CI_CD_workflow_with_a_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# GitHub Actions - Run a CI/CD workflow with a bundle that runs a pipeline update

[← Run a CI/CD workflow that updates a Git folder](<02_Run_a_CI_CD_workflow_that_updates.md>) · [Run a CI/CD workflow that builds a JAR and deploys a bundle →](<04_Run_a_CI_CD_workflow_that_builds_a.md>) · section 3/4 of [GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use GitHub Actions developed for Azure Databricks in your CI/CD workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example GitHub Actions YAML file triggers a test deployment that validates, deploys, and runs the specified job in the bundle within a pre-production target named `dev` as defined within a bundle configuration file.

### Requirements

This example requires that there is:

- A user-defined environment variable `DATABRICKS_BUNDLE_TARGET`.
- A bundle configuration file at the root of the repository, which is explicitly declared through the GitHub Actions YAML file's setting `working-directory: .` This bundle configuration file should define an Azure Databricks workflow named `sample_job` and a target named `dev`. For example:

  ```yaml
  # This is a bundle definition for pipeline_update.
  bundle:
    name: pipeline_update

  include:
    - resources/*.yml

  variables:
    catalog:
      description: The catalog to use
    schema:
      description: The schema to use

  resources:
    jobs:
      sample_job:
        name: sample_job

        parameters:
          - name: catalog
            default: ${var.catalog}
          - name: schema
            default: ${var.schema}

        tasks:
          - task_key: refresh_pipeline
            pipeline_task:
              pipeline_id: ${resources.pipelines.sample_pipeline.id}

        environments:
          - environment_key: default
            spec:
              environment_version: '4'

    pipelines:
      sample_pipeline:
        name: sample_pipeline
        catalog: ${var.catalog}
        schema: ${var.schema}
        serverless: true
        root_path: '../src/sample_pipeline'

        libraries:
          - glob:
              include: ../src/sample_pipeline/transformations/**

        environment:
          dependencies:
            - --editable ${workspace.file_path}

  targets:
    dev:
      mode: development
      default: true
      workspace:
        host: <dev-workspace-url>
      variables:
        catalog: my_catalog
        schema: ${workspace.current_user.short_name}
    prod:
      mode: production
      workspace:
        host: <production-workspace-url>
        root_path: /Workspace/Users/someone@example.com/.bundle/${bundle.name}/${bundle.target}
      variables:
        catalog: my_catalog
        schema: prod
      permissions:
        - user_name: someone@example.com
          level: CAN_MANAGE
  ```

  For more information about bundle configuration, see [Declarative Automation Bundles configuration](<../settings_e2ab5f/_index.md>).
- A GitHub secret named `SP_TOKEN`, representing the Azure Databricks access token for an Azure Databricks [service principal](<../../25_Administration/service_principals.md>) that is associated with the Azure Databricks workspace to which this bundle is being deployed and run. To create a token:

  1. Create a Databricks service principal. See  [Add service principals to your account](<../../25_Administration/manage_service_principals/_index.md>).
  2. Generate a secret for the service principal. See  [Step 1: Create an OAuth secret](<../oauth_m2m/_index.md>). Copy the secret and client ID values.
  3. Manually generate a Databricks access token (account or workspace) using the copied secret and client ID values. See [Generate an account-level access token](<../oauth_m2m/_index.md>).
  4. Copy the `access_token` value from the JSON response. Add a GitHub secret named `SP_TOKEN` to Actions in your repository and use the Databricks access token as the secret value. See [Encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets).

  The `DATABRICKS_TOKEN` [unified authentication environment variable](<../env_vars.md>) is set in the action to the `SP_TOKEN` you configured.

### Create the Action

Now add a file `.github/workflows/pipeline_update.yml` to your repository with the following YAML:

```yaml
# This workflow validates, deploys, and runs the specified bundle
# within a pre-production target named "dev".
name: 'Dev deployment'

# Ensure that only a single job or workflow using the same concurrency group
# runs at a time.
concurrency: 1

# Trigger this workflow whenever a pull request is opened against the repo's
# main branch or an existing pull request's head branch is updated.
on:
  pull_request:
    types:
      - opened
      - synchronize
    branches:
      - main

jobs:
  # Used by the "pipeline_update" job to deploy the bundle.
  # Bundle validation is automatically performed as part of this deployment.
  # If validation fails, this workflow fails.
  deploy:
    name: 'Deploy bundle'
    runs-on: ubuntu-latest

    steps:
      # Check out this repo, so that this workflow can access it.
      - uses: actions/checkout@v3

      # Download the Databricks CLI.
      # See https://github.com/databricks/setup-cli
      - uses: databricks/setup-cli@main

      # Deploy the bundle to the "dev" target as defined
      # in the bundle's settings file.
      - run: databricks bundle deploy
        working-directory: .
        env:
          DATABRICKS_TOKEN: ${{ secrets.SP_TOKEN }}
          DATABRICKS_BUNDLE_TARGET: dev

  # Validate, deploy, and then run the bundle.
  pipeline_update:
    name: 'Run pipeline update'
    runs-on: ubuntu-latest

    # Run the "deploy" job first.
    needs:
      - deploy

    steps:
      # Check out this repo, so that this workflow can access it.
      - uses: actions/checkout@v3

      # Use the downloaded Databricks CLI.
      - uses: databricks/setup-cli@main

      # Run the Databricks workflow named "sample_job" as defined in the
      # bundle that was just deployed.
      - run: databricks bundle run sample_job --refresh-all
        working-directory: .
        env:
          DATABRICKS_TOKEN: ${{ secrets.SP_TOKEN }}
          DATABRICKS_BUNDLE_TARGET: dev
```

You may also want to trigger production deployments. The following GitHub Actions YAML file can exist in the same repo as the preceding file. This file validates, deploys, and runs the specified bundle within a production target named “prod” as defined within a bundle configuration file.

```yaml
# This workflow validates, deploys, and runs the specified bundle
# within a production target named "prod".
name: 'Production deployment'

# Ensure that only a single job or workflow using the same concurrency group
# runs at a time.
concurrency: 1

# Trigger this workflow whenever a pull request is pushed to the repo's
# main branch.
on:
  push:
    branches:
      - main

jobs:
  deploy:
    name: 'Deploy bundle'
    runs-on: ubuntu-latest

    steps:
      # Check out this repo, so that this workflow can access it.
      - uses: actions/checkout@v3

      # Download the Databricks CLI.
      # See https://github.com/databricks/setup-cli
      - uses: databricks/setup-cli@main

      # Deploy the bundle to the "prod" target as defined
      # in the bundle's settings file.
      - run: databricks bundle deploy
        working-directory: .
        env:
          DATABRICKS_TOKEN: ${{ secrets.SP_TOKEN }}
          DATABRICKS_BUNDLE_TARGET: prod

  # Validate, deploy, and then run the bundle.
  pipeline_update:
    name: 'Run pipeline update'
    runs-on: ubuntu-latest

    # Run the "deploy" job first.
    needs:
      - deploy

    steps:
      # Check out this repo, so that this workflow can access it.
      - uses: actions/checkout@v3

      # Use the downloaded Databricks CLI.
      - uses: databricks/setup-cli@main

      # Run the Databricks workflow named "sample_job" as defined in the
      # bundle that was just deployed.
      - run: databricks bundle run sample_job --refresh-all
        working-directory: .
        env:
          DATABRICKS_TOKEN: ${{ secrets.SP_TOKEN }}
          DATABRICKS_BUNDLE_TARGET: prod
```
