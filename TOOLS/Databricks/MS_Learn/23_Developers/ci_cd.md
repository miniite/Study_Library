---
id: "TOOLS/Databricks/MS_Learn/23_Developers/ci_cd"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/ci-cd"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CI/CD with Databricks Git folders

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/ci-cd)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Databricks Git folders in CI/CD workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/ci-cd](https://learn.microsoft.com/en-us/azure/databricks/repos/ci-cd); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Databricks Git folders in your CI/CD flows to keep work in source control and integrate it with your data engineering workflows. For a broader overview of CI/CD with Azure Databricks, see [CI/CD on Azure Databricks](<ci_cd_c51792/_index.md>).

## Usage flows

Automation for Git folders centers on initial folder configuration and on the Azure Databricks [Repos REST API](https://docs.databricks.com/api/workspace/repos) for automating Git operations from Azure Databricks jobs. Before you build automation:

- Review the remote Git repositories you will use.
- Choose the right repos and branches for each stage (development, integration, staging, production).

There are three main flows:

- **Admin flow**: A Azure Databricks workspace admin creates top-level folders to host production Git folders. The admin clones a repository and branch when creating each folder and can name them by purpose (for example, "Production", "Test", or "Staging"). See [Create a production Git folder](#production-folder).
- **User flow**: A user creates a Git folder under `/Workspace/Users/<email>/` from a remote repository, works on a user-specific branch, and pushes commits to the remote. See [Collaborate using Git folders](#collaborate).
- **Merge flow**: After pushing from a Git folder, users open pull requests (PRs). When a PR is merged, automation can pull changes into production Git folders using the Azure Databricks Repos API.

## Collaborate using Git folders

Collaborate with others by pulling and pushing changes from the Azure Databricks UI. A common pattern is to use a feature or development branch to aggregate work.

To collaborate on a feature branch:

1. [Clone your existing Git repository to your Databricks workspace](<git_operations_with_repos/_index.md>).
2. In the Git folders UI, [create a feature branch](<git_operations_with_repos/03_Access_the_Git_dialog.md#create-a-new-branch>) from the main branch. You can use multiple feature branches as needed.
3. Edit Azure Databricks notebooks and other files in the repo.
4. [Commit and push your changes](<git_operations_with_repos/_index.md>) to the remote repository.
5. Other contributors can clone the repo into their own user folder. They work on a branch, change notebooks and files in the Git folder, then [commit and push](<git_operations_with_repos/_index.md>) to the remote.
6. When ready, create a PR on your Git provider, review with your team, and merge into the deployment branch.

Note

Databricks recommends that each developer work on their own branch. For resolving merge conflicts, see [Resolve merge conflicts](<git_operations_with_repos/_index.md>).

## Choose a CI/CD approach

Databricks recommends [Declarative Automation Bundles](<bundles_ac2b9f.md>) to package and deploy CI/CD workflows. If you prefer to deploy only code into the workspace, you can use a production Git folder instead. For a broader CI/CD overview, see [CI/CD on Azure Databricks](<ci_cd_c51792/_index.md>).

Tip

Define resources such as jobs and pipelines in source using bundles, then create, deploy, and manage them in workspace Git folders. See [Collaborate on bundles in the workspace](<workspace.md>).

## Create a production Git folder

Production Git folders are different from user-level Git folders under `/Workspace/Users/`. User-level folders are local checkouts where users develop and push changes. Production Git folders are created by admins outside user folders, hold deployment branches, and are the source for automated workflows. They should be updated only by automation when PRs are merged into deployment branches. Restrict production Git folders to run-only access for most users. Allow only admins and Azure Databricks service principals to edit them.

![Git production folders mapped to the main branch on a remote repository.](<../_media/add_production_folder1_4d4b4a_b4fa67.png>)

To create a production Git folder:

1. Choose the Git repository and branch for deployment.
2. Create or use a service principal and configure a Git credential so it can access that repository.
3. Create a Azure Databricks Git folder for the repo and branch in a subfolder under **Workspace** (for example, per project, team, or stage).
4. Select the folder, then **Share** (or right-click **Share (Permissions)** in the Workspace tree).
5. Assign permissions levels:

   - **Can Run** for project users who need to run workflows.
   - **Can Run** for any Azure Databricks service principal that runs automation against this folder.
   - Optionally **Can View** for all workspace users to support discovery and sharing.

   ![The Sharing Git folder modal dialog window.](<../_media/add_production_folder2_c0221a_ee9b23.png>)
6. Click **Add**.
7. Keep the production Git folder in sync with the remote branch using one of these options:

   - **External CI/CD**: Use tools such as GitHub Actions to pull the latest commits when a PR is merged into the deployment branch. For an example, see [Run a CI/CD workflow that updates a Git folder](<github/_index.md>).
   - **Scheduled job**: If external CI/CD isn't available, run a scheduled job that updates the Git folder. Use a simple notebook that runs on a schedule:

   ```python
   from databricks.sdk import WorkspaceClient
   w = WorkspaceClient()
   w.repos.update(w.workspace.get_status(path="<git-folder-workspace-full-path>").object_id, branch="<branch-name>")
   ```

For more information about automating with the Repos API, see the [Databricks REST API documentation for Repos](https://docs.databricks.com/api/workspace/repos).
