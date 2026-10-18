---
id: "TOOLS/Databricks/MS_Learn/23_Developers/get_access_tokens_from_git_provider/01_GitHub"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect your Git provider to Databricks - GitHub

[← overview](<_index.md>) · [GitLab →](<02_GitLab.md>) · section 1/4 of [Connect your Git provider to Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to configure Git credentials and connect Azure Databricks to a Git provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider](https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section covers GitHub and GitHub Advanced Enterprise.

### Databricks GitHub app (recommended)

For hosted GitHub accounts, Databricks recommends using the [Databricks GitHub app](https://github.com/apps/databricks) for authentication instead of personal access tokens (PATs). The GitHub app uses OAuth 2.0 with encrypted repository traffic, renews tokens automatically, and lets you scope access to specific repositories.

Note

- GitHub Enterprise Server doesn't support linking your GitHub account. Use a [personal access token](#github-personal-access-token) instead.
- [Enterprise Managed Users](https://docs.github.com/en/enterprise-cloud@latest/apps/using-github-apps/installing-your-own-github-app) can't install GitHub Apps on their user accounts. Use a personal access token instead, which works with both organization and personal repositories.

To link your GitHub account with the Databricks GitHub app:

1. Click your user icon and select **Settings**.
2. Click the **Linked accounts** tab.
3. Click **Add Git credential**.
4. Set your provider to **GitHub**, select **Link Git account**, and click **Link**.

   ![Link GitHub account in Databricks](<../../_media/link_github_account_in_databricks_3c45aa_281108.png>)
5. On the Databricks GitHub app authorization page, click **Authorize Databricks** to authorize the app. This allows Azure Databricks to perform Git operations on your behalf, such as cloning repositories. See [Authorizing GitHub Apps](https://docs.github.com/en/apps/using-github-apps/authorizing-github-apps) in the GitHub documentation.
6. Install the Databricks GitHub app on repositories that you want to access from Git folders:

   1. Open the [Databricks GitHub app installation page](https://github.com/apps/databricks/installations/new). To install the app, you must be an organization owner, or a repository admin for the repositories you want to access. On a personal account, you must be the account owner.
   2. Select the account that owns the repositories you want to access.
   3. Optionally, choose **Only select repositories** to limit access to specific repositories.
   4. Click **Install**.

   For more information, see [About installing GitHub Apps](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-github-marketplace-for-your-organizations#about-installing-github-apps).

Azure Databricks stores your access and refresh tokens following standard OAuth 2.0 integration. GitHub manages all other access control. Access tokens expire after 8 hours. Refresh tokens expire after 6 months of inactivity, requiring you to reconfigure your credentials. You can optionally encrypt tokens using [customer-managed keys](<../../26_Security_compliance/customer_managed_keys.md>).

### Classic personal access token

To create a classic personal access token in GitHub:

1. Click your user icon, then click **Settings**.
2. Click **Developer settings**.
3. Click **Personal access tokens** > **Tokens (classic)**.
4. Click **Generate new token (classic)**.
5. Enter a note to indicate the purpose of the token.
6. Select the **repo** scope. If your repository uses GitHub Action workflows, also select the **workflow** scope.
7. Click **Generate token**.
8. Copy the token and enter it in Azure Databricks under **Settings** > **Linked accounts**.

For single sign-on, see [Authorizing a personal access token for use with single sign-on](https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-saml-single-sign-on/authorizing-a-personal-access-token-for-use-with-saml-single-sign-on).

### Fine-grained personal access token

Fine-grained PATs grant access only to the specific resources you need. To create one in GitHub:

1. Click your user icon, then click **Settings**.
2. Click **Developer settings**.
3. Click **Personal access tokens** > **Fine-grained tokens**.
4. Click **Generate new token**.
5. Configure the token:

   - **Token name**: Enter a unique, memorable name.
   - **Description**: Describe the token's purpose.
   - **Resource owner**: Select the GitHub organization that owns the repositories you'll access.
   - **Expiration**: Choose an expiration period (default is 30 days).
   - **Repository access**: Select only the repositories needed for Git folder version control.
   - **Permissions**: Click **Add permissions** and set **Contents** to **Read and write**. See [GitHub's documentation on the Contents scope](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens?apiVersion=2022-11-28#repository-permissions-for-contents) and [Permissions required for fine-grained personal access tokens](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens).
6. Click **Generate token**.
7. Copy the token and enter it in Azure Databricks under **Settings** > **Linked accounts**.
