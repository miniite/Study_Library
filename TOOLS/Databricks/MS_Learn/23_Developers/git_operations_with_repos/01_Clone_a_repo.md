---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/01_Clone_a_repo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Clone a repo

[← overview](<_index.md>) · [Use Git CLI commands →](<02_Use_Git_CLI_commands.md>) · section 1/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you clone a remote repository, Databricks creates a Git folder in your workspace that contains the repo contents and tracks changes. You can create Git folders using the Azure Databricks UI or the web terminal.

Note

- You must have `CAN MANAGE` permission on the parent folder where you want to create the Git folder.
- Your workspace must have Git credentials configured. See [Connect your Git provider to Databricks](<../get_access_tokens_from_git_provider/_index.md>).

### Clone from the UI

1. In the sidebar, select **Workspace** and browse to the folder where you want to create the Git repo clone.
2. Click **Create** > **Git folder**.
3. In the **Create Git folder** dialog, provide the following information:

   | Field | Description |
   | --- | --- |
   | Git repository URL | The URL of the Git repository you want to clone, in the format `https://example.com/organization/project.git`. |
   | Git provider | The Git provider for the repository you want to clone. |
   | Git folder name | The name of the folder in your workspace that contains the contents of the cloned repo. |
   | Sparse checkout mode | Whether to use [sparse checkout](#sparse), which clones only a subset of your repository's directories using a cone pattern. This is useful if your repository exceeds the [size limits](<../limits/_index.md>). |
4. Click **Create Git folder**. The remote repository contents are cloned to your workspace, and you can start working with supported Git operations. When your workspace is eligible, the Git folder is created with [Git CLI access](#use-git-cli) automatically. See [When does a Git folder get Git CLI access?](#cli-eligibility).

### Clone from the web terminal

You can also create Git folders with CLI access directly from the web terminal:

1. Access the web terminal. See [Run shell commands in Azure Databricks web terminal](<../../18_Compute/web_terminal.md>).
2. Navigate to the parent directory in `/Workspace`:

   ```bash
   cd /Workspace/Users/<your-email>/<project>
   ```
3. Clone your repository:

   ```bash
   git clone <remote-url>
   ```

   The `git clone` command uses the Git credentials configured in your workspace. See [Connect your Git provider to Databricks](<../get_access_tokens_from_git_provider/_index.md>).
4. Refresh your browser to see the new folder in the workspace file browser.
