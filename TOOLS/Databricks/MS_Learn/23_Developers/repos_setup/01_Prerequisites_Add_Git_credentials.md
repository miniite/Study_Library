---
id: "TOOLS/Databricks/MS_Learn/23_Developers/repos_setup/01_Prerequisites_Add_Git_credentials"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Git integration for Git folders - Prerequisites + Add Git credentials

[← overview](<_index.md>) · [Multiple Git credentials per user →](<02_Multiple_Git_credentials_per_user.md>) · section 1/5 of [Configure Git integration for Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Configure Git integration for Databricks Git folders, including credentials, network connectivity, and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup](https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Before you begin, confirm the following:

- Git folders are enabled in your workspace (enabled by default). See [Enable or disable Databricks Git folders](<../enable_disable_repos_with_api.md>).
- You have a Git provider account (GitHub, GitLab, Azure DevOps, Bitbucket, or AWS CodeCommit).
- For private repositories or write operations, you have a personal access token (PAT) or OAuth credentials from your Git provider. See [Connect your Git provider to Databricks](<../get_access_tokens_from_git_provider/_index.md>).

  Note

  You can clone public remote repositories without Git credentials. To modify a public remote repository or to work with private repositories, configure Git credentials with **Write** permissions.

To configure Git credentials in Databricks:

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. Click **Linked accounts**.
3. Click **Add Git credential**.
4. Select your Git provider from the drop-down menu. Some providers offer OAuth account linking, while others require a personal access token (PAT). If you link your account using OAuth, complete the authentication flow and skip to the last step.
5. Enter your email in the **Git provider email** field.
6. Paste your PAT in the **Token** field. For instructions on creating a PAT, see [Connect your Git provider to Databricks](<../get_access_tokens_from_git_provider/_index.md>). If your organization has SAML SSO enabled in GitHub, [authorize your personal access token for SSO](https://docs.github.com/en/github/authenticating-to-github/authorizing-a-personal-access-token-for-use-with-saml-single-sign-on).
7. Click **Save**.

You can also manage Git credentials using the [Databricks Repos API](https://docs.databricks.com/api/workspace/repos).

### Add a Git credential for a group (role)

If your workspace uses [role-based access control (RBAC)](<../../26_Security_compliance/rbac.md>), a group can carry its own Git credential. This credential authenticates all Git operations that run as the group. That includes cloning the repository for a Git job whose **Run as** is the group, and cloning, committing, and pushing when a user [acts as the group](<../../26_Security_compliance/switch_roles.md>).

A group Git credential gives every user who assumes the role consistent access to the Git provider for work that runs as the role, such as jobs, Terraform, and API access. It does not depend on any individual's personal credential or its repository permissions.

You must have **Manage** permission on the group to add a Git credential to it.

To add a Git credential to a group:

1. Go to **Settings** > **Identity and access** > **Groups** and open the group.
2. Go to the **Git integration** tab.
3. Select the **Git provider**, enter a personal access token (or connect using OAuth), and set the **Git username** and **Git email** for the group.
4. Click **Save**.

Each group can have up to 10 Git credentials per workspace, shared across all users who assume the group.

#### Token permissions

Azure Databricks recommends a read-only token for a group's Git credential. Everyone who assumes the role shares the credential, so a read-only token limits the damage if the token leaks or someone misuses it. It can clone, but it cannot push, delete branches, or author commits under the group's Git identity. With a read-only credential, users author against the role's data and then push with their own personal credential, so your Git provider attributes commits to the individual developer. For the authoring workflow, see [Author in a Git folder while acting as a role](<../git_operations_with_repos/_index.md>).

Grant the token write access only if you want users to commit and push while acting as the group. Because the workspace UI commits and pushes in a single action, committing as the group requires write access. Your Git provider attributes those commits to the group's Git identity rather than the individual.

#### Underlying Git account

Back the group's credential with a dedicated service or bot account (for example, a GitHub machine user or a GitLab deploy token) rather than a personal user's token. A personal token ties the group's Git access to one person's lifecycle: if that user leaves, rotates the token, or a workspace admin deactivates the account, Git jobs running as the group break, and your Git provider attributes the group's non-interactive commits to that individual. A dedicated service account avoids that coupling, and you can rotate it independently of any team member.

### Azure DevOps

By default, Git integration uses your Microsoft Entra ID token if you don't enter a token or app password. If you provide an Azure DevOps personal access token, Git integration uses that instead. See [Personal access token](<../get_access_tokens_from_git_provider/_index.md>).

After you update your Azure password, re-authenticate with Databricks. Otherwise, the Azure DevOps connection validation can take up to 24 hours.

If you can't clone a repository using Azure DevOps with Microsoft Entra ID authentication, see [Issue with a conditional access policy (CAP) for Microsoft Entra ID](<../limits/_index.md>).
