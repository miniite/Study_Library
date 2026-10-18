---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/02_Use_Git_CLI_commands"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Use Git CLI commands

[← Clone a repo](<01_Clone_a_repo.md>) · [Access the Git dialog →](<03_Access_the_Git_dialog.md>) · section 2/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control access to **Git CLI support for Git folders** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Git folders with Git CLI access let you run standard Git commands on serverless compute, from a notebook, the web terminal, or Genie Code. You can:

- Run any Git command including `git stash`, `git push --force`, and `git rebase -i`.
- Integrate linting and code scanning with pre-commit hooks.
- Work with repositories that exceed the 2 GB memory and 4 GB disk limits of standard Git folders.
- Use Git submodules and Large File Storage (LFS).
- Stage multiple commits locally before pushing to the remote repository.

### Git CLI compute requirements

The required compute depends on how you use a CLI-enabled Git folder:

| Operation | Compute requirement |
| --- | --- |
| Create a Git folder with CLI access from the UI | [serverless compute](<../../18_Compute/serverless.md>) |
| Run Git operations from the Git folders UI (pull, push, commit) | [serverless compute](<../../18_Compute/serverless.md>) |
| Run Git CLI commands from a notebook, the web terminal, or Genie Code | [serverless compute](<../../18_Compute/serverless.md>) (environment version 5 or above) or classic compute (Databricks Runtime 17.0 or above) |

To enable serverless compute, see [Connect to serverless compute](<../../18_Compute/serverless.md>).

If your Git provider requires private network connectivity, see [Configure network connectivity](<../repos_setup/_index.md>).

Note

You can also run Git CLI commands from an IDE or terminal connected to Azure Databricks compute over an [SSH tunnel](<../../15_Machine_learning/ssh_tunnel/_index.md>). This meets the compute requirement for Git CLI commands in the terminal.

### When does a Git folder get Git CLI access?

When you create a Git folder from the [UI](#clone-ui), Azure Databricks enables Git CLI access automatically if your workspace is eligible. If your workspace isn't eligible, Azure Databricks creates a standard Git folder instead, and you can still perform Git operations from the Git folders UI.

A Git folder that you create from the UI gets Git CLI access when all of the following are true:

- The Git CLI preview is enabled for your workspace. Workspace admins control this from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
- Serverless compute is available in your workspace. See [Connect to serverless compute](<../../18_Compute/serverless.md>).
- Azure Databricks can reach your Git provider from serverless compute. Azure Databricks verifies connectivity before it clones the repository. If your Git provider requires private network connectivity, see [Configure network connectivity](<../repos_setup/_index.md>).
- During Public Preview, repositories are limited to 10,000 files. Repositories that exceed this limit clone as standard Git folders instead.

Git folders that you clone from the [web terminal](#clone-terminal) always have Git CLI access.

### Create a Git folder with Git CLI access

To create a Git folder with CLI access:

- If you use the [UI](#clone-ui), Azure Databricks creates the Git folder with Git CLI access automatically when your workspace is eligible. See [When does a Git folder get Git CLI access?](#cli-eligibility). If your workspace isn't eligible, Azure Databricks creates a standard Git folder instead.
- If you use the [web terminal](#clone-terminal), any repository that you clone has Git CLI access automatically.

After you create a Git folder with CLI access, run any standard Git command from the web terminal. To open a web terminal, see [Launch the web terminal](<../../18_Compute/web_terminal.md#launch>).

```bash
cd /Workspace/Users/<your-email>/<project>/my-repo

# Interactive rebase
git rebase -i main

# Stash uncommitted changes
git stash

# Work with submodules
git submodule update --init --recursive
```

### Git CLI limitations

Git folders with CLI access have the following limitations:

- [Git URL allowlists](<../repos_setup/_index.md>) apply to Git operations that you run from the Azure Databricks UI, but aren't enforced for Git commands that you run directly with the Git CLI.
- Git folders with Git CLI access aren't returned by the [List Repos API](https://docs.databricks.com/api/workspace/repos/list).

### Troubleshoot Git CLI operations

- **Git operations are disabled in the workspace UI**: Serverless compute isn't enabled in your workspace. You can still run Git commands from the web terminal. To enable serverless compute, see [Connect to serverless compute](<../../18_Compute/serverless.md>).
- **Terminal prompts you to select a credential**: Git CLI operations use your stored workspace [Git credentials](<../repos_setup/_index.md>) automatically. Azure Databricks infers the Git provider from the remote URL and uses the [default credential](<../repos_setup/_index.md>) for that provider. If Azure Databricks can't identify a single credential to use, you're prompted to select one. To avoid the prompt, set the `DB_GIT_CREDENTIAL_NAME` environment variable to the name of the credential you want to use. Azure Databricks remembers the credential you use for a repository and reuses it.
- **Git operations fail with permission errors**: Verify that you have `CAN MANAGE` permission on the parent folder and that your workspace Git credentials are valid. See [Connect your Git provider to Databricks](<../get_access_tokens_from_git_provider/_index.md>).
