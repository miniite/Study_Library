---
id: "TOOLS/Databricks/MS_Learn/23_Developers/github/01_Databricks_GitHub_Actions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# GitHub Actions - Databricks GitHub Actions

[← overview](<_index.md>) · [Run a CI/CD workflow that updates a Git folder →](<02_Run_a_CI_CD_workflow_that_updates.md>) · section 1/4 of [GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use GitHub Actions developed for Azure Databricks in your CI/CD workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/github); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks has developed the following [GitHub Actions](https://github.com/features/actions) for your CI/CD workflows on GitHub. Add GitHub Actions YAML files to your repo's `.github/workflows` directory.

Note

This article covers GitHub Actions, which is developed by a third party. To contact the provider, see [GitHub Actions Support](https://support.github.com/features/actions).

| GitHub Action | Description |
| --- | --- |
| [databricks/setup-cli](https://github.com/databricks/setup-cli) | A composite action that sets up the Databricks CLI in a GitHub Actions workflow. |

Note

To deploy a Databricks app through CI/CD, see [CI/CD for Databricks Apps with GitHub Actions](<../../19_Apps/cicd_github_actions/_index.md>). App workflows deploy from the app's Git repository (`git_source`) rather than uploading files. To automatically redeploy the app on every push without maintaining a workflow, use [automatic Git deployments](<../../19_Apps/deploy/_index.md>).
