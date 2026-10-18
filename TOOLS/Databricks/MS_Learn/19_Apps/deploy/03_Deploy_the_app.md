---
id: "TOOLS/Databricks/MS_Learn/19_Apps/deploy/03_Deploy_the_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a Databricks app - Deploy the app

[← Prepare for deployment](<02_Prepare_for_deployment.md>) · [Post-deployment behavior →](<04_Post_deployment_behavior.md>) · section 3/7 of [Deploy a Databricks app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Deploy a Azure Databricks app from a workspace folder or Git repository using the UI or CLI, then redeploy or roll back to a previous version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/deploy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections describe how to deploy from a workspace folder or directly from a Git repository.

### Deploy from a workspace folder

#### Databricks UI

To deploy an app from the Azure Databricks UI:

1. Upload the app files to your Azure Databricks workspace. For instructions, see [Import a file](<../../06_Data_guides/workspace_basics.md#import-a-file>).
2. In your Databricks workspace, click the ![App icon.](<../../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
3. Select your app in the **Name** column.
4. Click **Deploy** and select the folder in your workspace where you uploaded the app files.
5. Click **Select**, then **Deploy**.

#### Databricks CLI

To deploy an app using the CLI:

1. Open a terminal and navigate to the directory that contains your app files.
2. Upload your app files to the Azure Databricks workspace using the `sync` command. Replace the path with the workspace location where you want to upload the files.

   ```bash
   databricks sync --watch . /Workspace/Users/my-email@org.com/my-app
   ```

   The `--watch` flag keeps the sync process running and automatically uploads changes when you modify files locally. To exclude specific files or directories from syncing, add them to a `.gitignore` file in your local app directory. Common files to exclude are `node_modules/`, `.env`, `__pycache__/`, `.DS_Store`, and any large data files or build artifacts.
3. Verify the upload by viewing the files in your workspace. Click the ![App icon.](<../../_media/appicon_0c97af_b070cd.svg>) app switcher > **Analytics and AI**, then click ![Workspace Icon](<../../_media/workspace_icon_bfdcac_473078.png>) **Workspace** and navigate to the directory you created for your app.
4. Deploy the app by running the following command. Replace the app name and source code path with your values.

   ```bash
   databricks apps deploy my-app-name \
      --source-code-path /Workspace/Users/my-email@org.com/my-app
   ```

   The CLI displays deployment progress and confirms when the app is running.

### Deploy from a Git repository

To deploy an app from a Git repository, add the repository at the app level, then specify the Git reference when you deploy it. Your Git repository must contain the app files, including `app.yaml`, dependencies, and entry point. All major Git providers are supported, including GitHub, GitLab, and Bitbucket. You can also deploy Git-backed apps using the UI, CLI, API, or Declarative Automation Bundles.

#### Databricks UI

To configure and deploy an app from Git:

1. Upload your app files to a Git repository.
2. In your Databricks workspace, click the ![App icon.](<../../_media/appicon_0c97af_b070cd.svg>) app switcher and select **Databricks Apps**.
3. Either select an existing app to edit, or click **+ Create app** and then **Create a custom app**. See [Create a custom Databricks app](<../create_custom_app.md>).
4. In the **Configure Git** step, enter the Git repository URL (for example, `https://github.com/org/repo`) and select a Git provider.
5. For a new app, enter the **Git reference (branch, tag, or commit)**. For GitHub or Azure DevOps repositories, if a branch is selected, optionally enable **Auto deploy on push events**. See [Enable automatic Git deployments](#automatic-deployments).
6. Click **Create app** or **Save** to return to the app overview page.
7. For private repositories, the app's service principal must have a Git credential configured. On the app overview page, click **Configure Git credential**. You must have `CAN MANAGE` permissions on the app's service principal to add a Git credential. Public repositories don't require a Git credential. For instructions for each provider, see [Connect your Git provider to Databricks](<../../23_Developers/get_access_tokens_from_git_provider/_index.md>).

Then, deploy the app:

1. On the app overview page, click **Deploy**.
2. Select **From Git**.
3. For **Git reference**, enter the branch name, tag, or commit SHA (for example, `main`, `v1.0.0`, or a commit hash).
4. For **Reference type**, specify the type of reference, such as a branch, tag, or commit.
5. (Optional) For **Source code path**, enter a path to a specific directory within the repository. The app treats that directory as the top-level directory and can't access files outside of it. If you don't specify a path, Databricks uses the repository root.
6. (Optional) To deploy automatically on every commit to the branch, enable **Auto deploy on push events**. You must set a **Branch to watch**. Optionally, you can include a **Source code path** to set a path other than the repo root. See [Enable automatic Git deployments](#automatic-deployments).
7. Click **Deploy**.

#### Databricks CLI

To deploy an app from Git using the CLI:

1. Upload your app files to a Git repository.
2. Configure the Git repository on the app when you create the app, or add it to an existing app. Supported providers include `gitHub`, `gitHubEnterprise`, `gitLab`, `gitLabEnterpriseEdition`, `bitbucketCloud`, `bitbucketServer`, `azureDevOpsServices`, and `awsCodeCommit`.

   To create a new app with a Git repository configured, use the [create](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/apps-commands#databricks-apps-create) command:

   ```bash
   databricks apps create my-app \
      --git-url https://github.com/org/repo --git-provider gitHub
   ```

   To add or update a Git repository on an existing app, use the [update](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/apps-commands#databricks-apps-update) command:

   ```bash
   databricks apps update my-app \
      --git-url https://github.com/org/repo --git-provider gitHub
   ```

   Set `--git-url` and `--git-provider` together (Databricks CLI 1.14.0 and above).
3. For private repositories, configure a Git credential for the app's service principal. You must have `CAN MANAGE` permissions on the app's service principal to add a Git credential. Public repositories don't require a Git credential.

   To add a Git credential to the app's service principal using the CLI, run:

   ```bash
   databricks git-credentials create --json '{
     "git_provider": "gitHub",
     "git_email": "your-email@example.com",
     "personal_access_token": "YOUR_TOKEN",
     "principal_id": YOUR_SP_ID,
     "name": "GitHub credentials for SP"
   }'
   ```

   Replace `YOUR_SP_ID` with the app's service principal ID. For instructions to get a personal access token for each provider, see [Connect your Git provider to Databricks](<../../23_Developers/get_access_tokens_from_git_provider/_index.md>).
4. Deploy the app by specifying the Git reference. Use exactly one of `--git-branch`, `--git-tag`, or `--git-commit`. Optionally, add `--git-source-code-path` to deploy from a subdirectory within the repository.

   ```bash
   databricks apps deploy my-app --git-branch main
   ```

   To deploy a specific tag or commit:

   ```bash
   databricks apps deploy my-app --git-tag v1.0.0
   ```

   ```bash
   databricks apps deploy my-app --git-commit abc123def456
   ```

   To deploy from a subdirectory within the repository:

   ```bash
   databricks apps deploy my-app --git-branch main --git-source-code-path apps/my-app
   ```

   The CLI displays deployment progress and confirms when the app is running.
5. To redeploy automatically on every push instead of running `deploy` manually, enable [automatic Git deployments](#automatic-deployments).

For branch or tag references, Azure Databricks deploys the most recent commit from that branch or tag. For commit SHA references, Azure Databricks always deploys that specific commit. If the service principal's Git credential is invalid or expired, the deployment fails.

Note

Apps created before Git deployment became generally available don't automatically grant creators `CAN MANAGE` permissions on the app's service principal. If you need to add a Git credential to an older app, ask a workspace admin to grant you `CAN MANAGE` permissions on the service principal.

Service principals support one Git credential per provider. If you update the credential elsewhere, such as through the account console, it replaces the existing credential for that provider.

#### Enable automatic Git deployments

Note

GitHub and Azure DevOps are the supported providers for automatic deployments.

When you enable automatic deployments, Azure Databricks registers a webhook (called a service hook on Azure DevOps) on your Git repository and redeploys your app each time the configured branch receives a new commit. Your deployed app stays in sync with your repository without any manual steps.

Automatic deployments require the following setup, which depends on your Git provider:

##### GitHub

- The Azure Databricks GitHub app must be installed on the repository.
- The repository must be private. Databricks doesn't support automatic deployments from public repositories.
- The app's service principal must have a Git credential with access to the repository. See [Connect your Git provider to Databricks](<../../23_Developers/get_access_tokens_from_git_provider/_index.md>).

Repositories are limited to 20 webhooks (250 for GitHub Enterprise).

##### Azure DevOps

Azure DevOps uses a service hook (rather than a Databricks-owned app) to trigger deployments. Azure Databricks creates the service hook using the Git credential of the user who enables automatic deployments, so:

- The user enabling automatic deployments must have a Git credential configured for the Azure DevOps repository. See [Connect your Git provider to Databricks](<../../23_Developers/get_access_tokens_from_git_provider/_index.md>).
- That credential must have the **Edit subscriptions** permission for service hooks in the Azure DevOps project. A credential that can only view the project can't create the service hook.

To enable automatic deployments, configure GitHub or Azure DevOps as the Git provider and enable **Auto deploy on push events**. You can do this in either of the following places:

- The **Configure Git** step of the Create custom app wizard. See [Create a custom Databricks app](<../create_custom_app.md>).
- The **Auto-deployment** badge in an existing app or by reconfiguring **App Settings**. Follow the steps in [Deploy from a Git repository](#deploy-git).

The Git reference must be a branch name. Tags aren't compatible with automatic deployments.

Note

If the app's service principal doesn't have a [Git credential](<../../23_Developers/get_access_tokens_from_git_provider/_index.md>) for the repository, Azure Databricks prompts you to add one when you enable automatic deployments. Authorizing access enables automatic deployments, but you must manually redeploy the app to start them.

To disable automatic deployments, click the **Auto-deployment** badge in an existing app and disable **Auto deploy on push events**. You can also reconfigure the settings in **App Settings**.

#### Enforce Git-only deployments

Workspace admins can require all apps in a workspace to deploy from Git repositories. Go to **Settings** > **Development** > **Apps** and turn on **Only allow app deployments from Git**. This setting is off by default.

When you enforce Git deployments:

- Users must configure a Git repository before creating an app.
- Users can only deploy from Git, not from workspace folders.
- Databricks disables app templates in the workspace.
- Users can't remove a Git repository from apps that have one.
- Existing apps continue to run, but users can't deploy or start them again unless the app has a Git repository.
