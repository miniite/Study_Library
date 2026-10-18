---
id: "TOOLS/Databricks/MS_Learn/23_Developers/github/02_Run_a_CI_CD_workflow_that_updates"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# GitHub Actions - Run a CI/CD workflow that updates a Git folder

[← Databricks GitHub Actions](<01_Databricks_GitHub_Actions.md>) · [Run a CI/CD workflow with a bundle that runs a pipeline update →](<03_Run_a_CI_CD_workflow_with_a_bundle.md>) · section 2/4 of [GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use GitHub Actions developed for Azure Databricks in your CI/CD workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example GitHub Actions YAML file updates a workspace Git folder when a remote branch updates. For information about the Git folder approach for CI/CD, see [Other tools for source control](<../ci_cd_c51792/_index.md>).

### Requirements

This example uses workload identity federation for GitHub Actions for enhanced security, and requires that you have added a [service principal](<../../25_Administration/manage_service_principals/_index.md>) in your account with a GitHub Actions federation policy. See [Enable workload identity federation for GitHub Actions](<../provider_github.md>).

Important

The federation policy subject (the identity of the federated token) must exactly match the expected token subject. For this example, the entity type and name is **Environment** and **Prod**. The constructed subject should be in the form `repo:my-github-org-or-user/my-repo:environment:Prod`.

After you create a service principal with a federation policy, set the `DATABRICKS_HOST` environment variable to your Azure Databricks host workspace and the `DATABRICKS_CLIENT_ID` environment variable to the service principal UUID. The `DATABRICKS_AUTH_TYPE` environment variable is set in the action. For information about Databricks environment variables, see [Environment variables and fields for unified authentication](<../env_vars.md>).

### Create the Action

Now add a file `.github/workflows/sync_git_folder.yml` to your repository with the following YAML:

```yaml
name: Sync Git Folder

concurrency: prod_environment

on:
  push:
    branches:
      # Set your base branch name here
      - git-folder-cicd-example

permissions:
  # These permissions are required for workload identity federation.
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    name: 'Update git folder'
    environment: Prod
    env:
      DATABRICKS_AUTH_TYPE: github-oidc
      DATABRICKS_HOST: ${{ vars.DATABRICKS_HOST }}
      DATABRICKS_CLIENT_ID: ${{ secrets.DATABRICKS_CLIENT_ID }} # This is the service principal UUID.

    steps:
      - uses: actions/checkout@v3
      - uses: databricks/setup-cli@main
      - name: Update git folder
        # Set your workspace path and branch name here
        run: databricks repos update /Workspace/<git-folder-path> --branch git-folder-cicd-example
```
