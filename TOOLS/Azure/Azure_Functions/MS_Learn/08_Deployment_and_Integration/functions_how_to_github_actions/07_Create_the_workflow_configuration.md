---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_github_actions/07_Create_the_workflow_configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy to Azure Functions by using GitHub Actions - Create the workflow configuration in the portal

[← Create the workflow from a template](<06_Create_the_workflow_from_a_templat.md>) · [Create the workflow configuration file →](<08_Create_the_workflow_configuration.md>) · section 7/9 of [Deploy to Azure Functions by using GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Set up continuous deployment for your Azure Functions app by using GitHub Actions with OpenID Connect (OIDC) authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use the portal to enable GitHub Actions, Functions handles all the setup automatically. You don't need to manually create a managed identity, configure credentials, or write a workflow file. Functions performs these tasks for you:

In your **Azure subscription**:

+ Creates a user-assigned managed identity and assigns it the [Website Contributor role](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/web-and-mobile#website-contributor) on your function app.
+ Adds a federated credential to the managed identity for GitHub OIDC authentication.

In your **GitHub repository**:

+ Adds the client ID, subscription ID, and tenant ID values as GitHub Actions secrets.
+ Creates a workflow file based on your application stack and commits it to `.github/workflows`.

### During function app create

You can get started quickly with GitHub Actions through the Deployment tab when you create a function in Azure portal. To add a GitHub Actions workflow when you create a new function app:

1. In the [Azure portal], select **Deployment** in the **Create Function App** flow.

1. Enable **Continuous Deployment** if you want each code update to trigger a code push to Azure portal.

1. Under **GitHub settings**, select **Authorize** to connect your GitHub account. Sign in with the GitHub account that has write access to your repository.

1. Enter your GitHub organization, repository, and branch. 

1. Optionally, select **Preview file** to view how the workflow file looks before it gets generated and added to your repository. 

1. Complete configuring your function app. Your GitHub repository now includes a new workflow file in `/.github/workflows/`.

### For an existing function app

To add a GitHub Actions workflow to an existing function app:

1. Go to your function app in the [Azure portal](https://portal.azure.com) and select **Deployment** > **Deployment Center**. 

1. Select **Continuous Deployment (CI/CD)**. For **Source**, select **GitHub**. If you don't see the default message *Building with GitHub Actions*, select **Change provider**, choose **GitHub Actions**, and select **OK**.

1. If you didn't already authorize GitHub access, select **Authorize**. Provide your GitHub credentials and select **Sign in**. To authorize a different GitHub account, select **Change Account** and sign in with another account. 

1. Select your GitHub **Organization**, **Repository**, and **Branch**. To deploy by using GitHub Actions, you must have write access to this repository. 

1. For **Workflow option**, select **Add a workflow**. This option creates a new workflow file in `/.github/workflows/`. To use an existing workflow, select **Use available workflow** and choose your workflow file.

1. In **Authentication settings**, choose **User-assigned identity** to use OpenID Connect (OIDC), which is recommended because it doesn't require you to store secrets in GitHub. Select your subscription and the **(New)** suggested identity name. A new user-assigned managed identity is created and granted access to the **Website Contributor** role. If you use an existing identity, you must first grant it access to **Website Contributor** role.  

    >**Important**
    >When you select **Basic authentication**, your publish profile, which contains shared secrets, is stored in GitHub Secrets. You must also [enable SCM basic authentication](https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment#enable-basic-authentication-for-deployments), which makes your app less secure.  

1. Select **Preview file** to see the workflow file that gets added to your GitHub repository in `.github/workflows/`.

1. Select **Save** to add the workflow file to your repository. Select the **Logs** tab to view the status of current and previous deployments.
