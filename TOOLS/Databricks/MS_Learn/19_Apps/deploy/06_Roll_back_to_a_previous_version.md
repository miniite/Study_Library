---
id: "TOOLS/Databricks/MS_Learn/19_Apps/deploy/06_Roll_back_to_a_previous_version"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a Databricks app - Roll back to a previous version

[← Update or redeploy the app](<05_Update_or_redeploy_the_app.md>) · [Troubleshoot deployment issues →](<07_Troubleshoot_deployment_issues.md>) · section 6/7 of [Deploy a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Deploy a Azure Databricks app from a workspace folder or Git repository using the UI or CLI, then redeploy or roll back to a previous version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps has no single rollback action. To roll back, redeploy a previous stable version of your app. The steps depend on whether your app deploys from a Git repository or a workspace folder. To choose a version to roll back to, review your app's deployment history on the **Deployments** tab of the app details page. See [View the details for a Databricks app](<../view_app_details.md>).

To list an app's deployments from the CLI, run the following:

```bash
databricks apps list-deployments my-app
```

### Roll back a Git-backed app

If your app deploys from a Git repository, redeploy the earlier commit or tag that contains the version you want. Because Git pins the exact source, this is the most reliable way to roll back.

#### Databricks UI

1. In your Azure Databricks workspace, click the ![App icon.](<../../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**, then select your app.
2. Click the arrow next to **Deploy** and select **Deploy using a different source**.
3. In the **Create deployment** dialog, select the **From Git** tab.
4. For **Git reference**, enter the branch name, tag, or commit SHA (for example, `main`, `v1.0.0`, or a commit hash).
5. For **Reference type**, specify the type of reference, such as a branch, tag, or commit.
6. For **Source code path**, enter the path to your app code in the repository.
7. Click **Deploy**.

#### Databricks CLI

To redeploy an earlier commit, run the following:

```bash
databricks apps deploy my-app --json '{"git_source": {"commit": "<old-commit-sha>"}}'
```

To redeploy a tag instead, run the following:

```bash
databricks apps deploy my-app --json '{"git_source": {"tag": "v1.0.0"}}'
```

Databricks recommends deploying production apps from Git so that every version maps to a specific commit or tag that you can redeploy. See [Best practices for Databricks Apps](<../best_practices.md>).

### Roll back a workspace-source app

If your app deploys from a workspace folder, redeploy a stable version of your source. Keep your app source under version control and redeploy a stable commit or tag, as described in [Roll back a Git-backed app](#rollback-git). If you deploy from a workspace folder that isn't under version control, restore a stable copy of your source to the folder and redeploy it:

1. Replace the files in your workspace folder with the version you want to roll back to.
2. Select the app, click **Deploy**, and deploy from that folder.

To identify the last successful deployment and when it ran, use the **Deployments** tab or `databricks apps list-deployments`. Databricks recommends pinning dependency versions and deploying from Git so that rollbacks are repeatable. See [Best practices for Databricks Apps](<../best_practices.md>).

For the full list of app deployment commands, see [`apps` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/apps-commands).
