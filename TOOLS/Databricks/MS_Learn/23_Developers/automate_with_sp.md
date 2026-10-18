---
id: "TOOLS/Databricks/MS_Learn/23_Developers/automate_with_sp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-sp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authorize a service principal to access Git folders

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-sp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure a Databricks service principal to access and interact with Databricks Git folders.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-sp](https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-sp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A service principal is a non-human identity used to authenticate automated workflows in Azure Databricks. When you automate Git folder operations, such as pulling the latest code before a job run or programmatically updating notebooks in a CI/CD pipeline, the service principal needs its own Git credentials to access your Git provider. This page explains how to link Git credentials to a service principal using the UI or CLI.

Tip

Use a service principal for automated or shared workflows like CI/CD pipelines and scheduled jobs. If you're working interactively as an individual user, use your own Git credentials instead. See [Connect your Git provider to Databricks](<get_access_tokens_from_git_provider/_index.md>).

Note

If you're using Azure DevOps with Microsoft Entra ID for automation, see [Authorize a Microsoft Entra service principal to access Git folders](<automate_with_ms_entra.md>) for specific configuration steps.

## Add Git credentials using the Azure Databricks UI

To link Git credentials to a service principal:

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar and select **Settings**.
3. Click the **Identity and access** tab.
4. Next to **Service principals**, click **Manage**.
5. Select the service principal that you want to update with Git credentials.
6. Click the **Git integration** tab.
7. Click **Add Git credential**.
8. Choose the Git provider from the dropdown menu and fill out the required fields.
9. Click **Save** or **Link**, depending on which provider you chose.

The service principal now uses the linked Git credentials when accessing your Azure Databricks workspace Git folder resources as part of your automation.

## Add Git credentials using the Databricks CLI

Configure service principal Git access using the Databricks CLI for automation workflows.

Note

Before you begin, verify that you have:

- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) installed and configured.
- A personal access token from your Git provider. See [Connect your Git provider to Databricks](<get_access_tokens_from_git_provider/_index.md>).

To provide authorized access to your Git folders for service principals using the Databricks CLI:

1. Create a service principal in your workspace:

   ```bash
   databricks service-principals create \
     --display-name "Git Automation Service Principal"
   ```

   Note the `applicationId` and `id` values from the output. You'll need them in the next steps.
2. Generate an OAuth secret for the service principal:

   ```bash
   databricks service-principal-secrets-proxy create \
     <service-principal-id>
   ```

   Replace `<service-principal-id>` with the 15-digit `id` value from the previous step.

   Copy the `secret` value from the output.
3. Add Git provider credentials for the service principal.

   Configure the Databricks CLI to authenticate as the service principal using OAuth:

   ```bash
   export DATABRICKS_HOST=<workspace-url>
   export DATABRICKS_CLIENT_ID=<application-id>
   export DATABRICKS_CLIENT_SECRET=<oauth-secret>
   ```

   Replace:

   - `<workspace-url>` with your workspace URL
   - `<application-id>` with the application ID from step 1
   - `<oauth-secret>` with the OAuth secret from step 2

   Then add the Git credentials:

   ```bash
   databricks git-credentials create <git-provider> \
     --personal-access-token <git-pat> \
     --git-email <git-email>
   ```

   Replace:

   - `<git-provider>` with your provider, such as `gitHub` or `gitLab`
   - `<git-pat>` with your Git provider personal access token
   - `<git-email>` with your Git email address

   Some Git providers require `--git-username` or `--git-email` to properly authenticate. GitHub, for example, requires at least one of these parameters.

The service principal can now access Git folders using the linked credentials.

## Retrieve service principals programmatically

Retrieve service principals for your workspace using the Databricks SDK, REST APIs, or CLI.

To use the Databricks SDK from a notebook:

1. Install the Databricks SDK: `%pip install databricks-sdk --upgrade`
2. Import `ApiClient` from `databricks.sdk.core`.
3. Call the service principals API.

For code examples, see the [Databricks SDK for Python documentation](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/iam/service_principals_v2.html).

You can also use `curl`, the Databricks CLI, or Terraform to work with service principals programmatically.

## Additional resources

- [Manage service principals](<../25_Administration/service_principals.md>)
- [Use service principals for CI/CD](<service_principals/_index.md>)
- [Automate Git folder operations with Terraform](<automate_with_terraform.md>)
