---
id: "TOOLS/Databricks/MS_Learn/19_Apps/cicd_github_actions/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD for Databricks Apps with GitHub Actions - Requirements

[← overview](<_index.md>) · [Step 3. Configure your bundle for production deployments →](<02_Step_3_Configure_your_bundle_for_p.md>) · section 1/4 of [CI/CD for Databricks Apps with GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Automate Databricks Apps deployments from GitHub Actions using Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/cicd-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A service principal in your Azure Databricks account that owns the deployed app. See  [Add service principals to your account](<../../25_Administration/manage_service_principals/_index.md>).
- A `databricks.yml` bundle configuration at the root of your GitHub repository declaring the app as a resource. See [app](<../../23_Developers/resources/_index.md>).
- The Databricks CLI installed locally for one-time setup tasks. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).

## Step 1. Configure workload identity federation

Workload identity federation lets the GitHub Actions runner authenticate with Azure Databricks using a short-lived OIDC token instead of storing credentials in your repository.

1. Follow the steps in [Enable workload identity federation for GitHub Actions](<../../23_Developers/provider_github.md>) to create a GitHub Actions federation policy on your service principal. Record the service principal application ID (UUID) and your workspace URL. You need both as variables in the workflow.
2. Grant the service principal `CAN MANAGE` permission on the app, or workspace permission to create apps if the app doesn't exist yet. See [Configure permissions for a Databricks app](<../permissions.md>).

## Step 2. Configure the GitHub repository

In your GitHub repository, create a deployment environment to store the workspace connection variables. Using an environment also lets you require manual approval before deployments run.

1. In **Settings** > **Environments**, create an environment named `prod` (or any name your workflow references).
2. For **Environment variables**, add the following:

| Variable | Value |
| --- | --- |
| `DATABRICKS_HOST` | Your workspace URL, for example `https://my-workspace.cloud.databricks.com` |
| `DATABRICKS_CLIENT_ID` | The service principal application ID from Step 1 |

Neither value is a credential. The federation policy on the service principal controls who can authenticate as it, so the client ID alone doesn't grant access. You don't need a client secret.
