---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_continuous_deployment/03_Configure_continuous_deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous deployment for Azure Functions - Configure continuous deployment

[← Select a build provider](<02_Select_a_build_provider.md>) · [Enable continuous deployment during app creation →](<04_Enable_continuous_deployment_durin.md>) · section 3/5 of [Continuous deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to continuously deploy Azure Functions projects by using the CI/CD workflow supported by your hosting plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [Azure portal](https://portal.azure.com) provides a **Deployment Center** for your function apps, which makes it easier to configure continuous deployment. The specific way you configure continuous deployment depends both on the type of source control repository in which your code resides and the [build provider](#build-providers) you choose.

In the [Azure portal](https://portal.azure.com), browse to your function app page and select **Deployment Center** under **Deployment** on the left pane. 

![Screenshot of the function app Deployment Center in the Azure portal where you choose your source repository.](<../../_media/deployment_center_choose_source_0e9ce0.png>)

Select the **Source** repository type where your project code is being maintained from one of these supported options:

**Azure Repos**

Define deployments from Azure Repos that use Azure Pipelines in the [Azure DevOps portal](https://go.microsoft.com/fwlink/?linkid=2245703). Don't define these deployments from your function app. For a step-by-step guide to creating an Azure Pipelines-based deployment from Azure Repos, see [Continuous delivery with Azure Pipelines](<../functions_how_to_azure_devops.md>).

**GitHub**

Define deployments from GitHub that use Azure Pipelines in the [Azure DevOps portal](https://go.microsoft.com/fwlink/?linkid=2245703). Don't define these deployments from your function app. For a step-by-step guide to creating an Azure Pipelines-based deployment from GitHub, see [Continuous delivery with Azure Pipelines](<../functions_how_to_azure_devops.md>).

**Bitbucket**

You can't deploy from Bitbucket by using Azure Pipelines. Instead, choose the [App Service build service](<_index.md>).

**Local Git**

You can't deploy from Local Git by using Azure Pipelines. Instead, choose the [App Service build service](<_index.md>).

**Azure Repos**

You can't deploy from Azure Repos by using GitHub Actions. Choose a different [build provider](#build-providers).

**GitHub**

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

To learn more about GitHub Actions deployments, including other ways to generate the workflow configuration file, see [Continuous delivery by using GitHub Actions](<../functions_how_to_github_actions/_index.md>).

**Bitbucket**

You can't deploy from Bitbucket by using GitHub Actions. Instead, choose the [App Service build service](<_index.md>).

**Local Git**

You can't deploy from Local Git by using GitHub Actions. Instead, choose the [App Service build service](<_index.md>).

**Azure Repos**

1. Go to your function app in the [Azure portal](https://portal.azure.com) and select **Deployment Center**.

1. For **Source**, select **Azure Repos**. If **App Service build service** provider isn't the default, select **Change provider**, select **App Service build service**, and then select **OK**.

1. Select values for **Organization**, **Project**, **Repository**, and **Branch**. Only organizations that belong to your Azure account are displayed. 

1. Select **Save** to create the webhook in your repository. 

**GitHub**

1. Go to your function app in the [Azure portal](https://portal.azure.com) and select **Deployment Center**.

1. For **Source**, select **GitHub**. If **App Service build service** provider isn't the default, select **Change provider**, select **App Service build service**, and then select **OK**.

1. If your GitHub access isn't already authorized, select **Authorize**. Provide your GitHub credentials and select **Sign in**. If you need to authorize a different GitHub account, select **Change Account** and sign in with another account.

1. Select values for **Organization**, **Repository**, and **Branch**. The values are based on the location of your code. 

1. Review all details and select **Save**. The service places a webhook in your chosen repository. 

When you push a new commit to the selected branch, the service pulls your code, builds your application, and deploys it to your function app.

**Bitbucket**

1. Go to your function app in the [Azure portal](https://portal.azure.com) and select **Deployment Center**. 

1. For **Source**, select **Bitbucket**. 

1. If you didn't already authorize access to Bitbucket, select **Authorize** and then **Grant access**. If requested, provide your Bitbucket credentials and select **Sign in**. If you need to authorize a different Bitbucket account, select **Change Account** and sign in with another account.

1. Select values for **Organization**, **Repository**, and **Branch**. The values are based on the location of your code. 

1. Review all details and select **Save**. The service places a webhook in your chosen repository. 

When you push a new commit to the selected branch, the service pulls your code, builds your application, and deploys it to your function app.

**Local Git**

1. Go to your function app in the [Azure portal](https://portal.azure.com) and select **Deployment Center**. 

1. For **Source**, select **Local Git** and select **Save**. 

1. You create a local repository in your existing App Service plan, which you access from the deployment site. Copy the **Git clone URI** and use it to create a clone of this new repository on your local computer.

When you push a new commit to the Local Git repository, the service pulls your code, builds your application, and deploys it to your function app.

---

After deployment finishes, the service deploys all code from the specified source to your app. At that point, changes in the deployment source trigger a deployment of those changes to your function app in Azure.

Configure continuous deployment in your repository by using one of these providers:

- [Continuous delivery with Azure Pipelines](<../functions_how_to_azure_devops.md>)
- [Continuous delivery by using GitHub Actions](<../functions_how_to_github_actions/_index.md>)

Each successful workflow run deploys a new application package. Deployment Center source control integration isn't available for Flex Consumption.

Configure your CI/CD workflow to build and push the container image, and then deploy the image to your function app. Each image update creates a Container Apps revision. For more information, see [Deploy to Azure Container Apps with GitHub Actions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/github-actions).
