---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_github_actions/06_Create_the_workflow_from_a_templat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy to Azure Functions by using GitHub Actions - Create the workflow from a template

[← Add credentials to GitHub](<05_Add_credentials_to_GitHub.md>) · [Create the workflow configuration in the portal →](<07_Create_the_workflow_configuration.md>) · section 6/9 of [Deploy to Azure Functions by using GitHub Actions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Set up continuous deployment for your Azure Functions app by using GitHub Actions with OpenID Connect (OIDC) authentication.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-github-actions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The best way to manually create a workflow configuration is to start from the officially supported template.

1. Choose either **Windows** or **Linux** to make sure that you get the template for the correct operating system.

    ### [Windows](#tab/windows)
    
    Deployments to Windows use `runs-on: windows-latest`. Containerized deployments require Linux.
    
    ### [Linux](#tab/linux)
    
    Deployments to Linux use `runs-on: ubuntu-latest`. Use Linux for containerized deployments.
    
    ---

1. Use the language-specific OIDC workflow template from the Azure Functions actions repository. Copy the full file contents into a new file named `.github/workflows/deploy-function-app.yml` in your repository:

    ### [.NET](#tab/dotnet/windows)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/oidc-auth-samples/windows-dotnet-functionapp-on-azure-oidc.yml" range="1-2,24-90":::
    
    ### [.NET](#tab/dotnet/linux)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/oidc-auth-samples/linux-dotnet-functionapp-on-azure-oidc.yml" range="1-2,24-90":::
    
    ### [Java](#tab/java/windows)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/oidc-auth-samples/windows-java-functionapp-on-azure-oidc.yml" range="1-2,22-90":::
    
    ### [Java](#tab/java/linux)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/oidc-auth-samples/linux-java-functionapp-on-azure-oidc.yml" range="1-2,22-90":::
    
    ### [JavaScript](#tab/javascript/windows)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/oidc-auth-samples/windows-node-functionapp-on-azure-oidc.yml" range="1-2,22-95":::
    
    ### [JavaScript](#tab/javascript/linux)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/oidc-auth-samples/linux-node-functionapp-on-azure-oidc.yml" range="1-2,22-95":::
    
    ### [Python](#tab/python/windows)
    
    Python functions aren't supported on Windows. Choose Linux instead.
    
    ### [Python](#tab/python/linux)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/oidc-auth-samples/python-functionapp-on-azure-oidc.yml" range="1-2,22-88":::
    
    ### [PowerShell](#tab/powershell/windows)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/oidc-auth-samples/powershell-functionapp-on-azure-oidc.yml" range="1-2,22-57":::
    
    ### [PowerShell](#tab/powershell/linux)
    
     PowerShell functions aren't supported on Linux. Choose Windows instead.

    ### [Container](#tab/container/windows)
    
    Container deployments aren't supported on Windows. Choose Linux instead.
    
    ### [Container](#tab/container/linux)
    
    :::code language="yml" source="~/azure-actions-workflow-samples/FunctionApp/linux-container-functionapp-on-azure.yml" range="1-2,9-57":::

    > **Important**
    > For new container-based function app deployments, use the native Azure Container Apps hosting model. See [Deploy to Azure Container Apps with GitHub Actions](https://learn.microsoft.com/en-us/azure/container-apps/github-actions). The `Azure/functions-container-action` shown here deploys container images to existing function app resources in Azure.

    Before you use this YAML file, complete the following steps:
    
    + Update the values of `REGISTRY`, `NAMESPACE`, `IMAGE`, and `TAG` based on your container registry. 
    + Update the container repository credentials in the `docker/login-action` action.
    
    --- 

1. In the template, update the `env:` variables for your project. Every template requires `AZURE_FUNCTIONAPP_NAME`. The other variables depend on your language:

    ### [.NET](#tab/dotnet)

    | Variable | Required | Description |
    | ---- | :-: | ---- |
    | `AZURE_FUNCTIONAPP_NAME` | Yes | Your function app name in Azure |
    | `DOTNET_VERSION` | Yes | The .NET version of your project (for example, `10.0.x`) |
    | `AZURE_FUNCTIONAPP_PROJECT_PATH` | No | Path to your project folder. Default: `.` (repository root) |

    ### [Java](#tab/java)

    | Variable | Required | Description |
    | ---- | :-: | ---- |
    | `AZURE_FUNCTIONAPP_NAME` | Yes | Your function app name in Azure. Must match `functionAppName` in pom.xml. |
    | `JAVA_VERSION` | Yes | The Java version of your project (for example, `21`) |
    | `POM_XML_DIRECTORY` | No | Path to the directory containing pom.xml. Default: `.` (repository root) |

    ### [JavaScript](#tab/javascript)

    | Variable | Required | Description |
    | ---- | :-: | ---- |
    | `AZURE_FUNCTIONAPP_NAME` | Yes | Your function app name in Azure |
    | `NODE_VERSION` | Yes | The Node.js version of your project (for example, `22`) |
    | `AZURE_FUNCTIONAPP_PROJECT_PATH` | No | Path to your project folder. Default: `.` (repository root) |

    ### [Python](#tab/python)

    | Variable | Required | Description |
    | ---- | :-: | ---- |
    | `AZURE_FUNCTIONAPP_NAME` | Yes | Your function app name in Azure |
    | `PYTHON_VERSION` | Yes | The Python version of your project (for example, `3.13.x`) |
    | `AZURE_FUNCTIONAPP_PROJECT_PATH` | No | Path to your project folder. Default: `.` (repository root) |

    ### [PowerShell](#tab/powershell)

    | Variable | Required | Description |
    | ---- | :-: | ---- |
    | `AZURE_FUNCTIONAPP_NAME` | Yes | Your function app name in Azure |
    | `AZURE_FUNCTIONAPP_PROJECT_PATH` | No | Path to your project folder. Default: `.` (repository root) |

    ### [Container](#tab/container)

    | Variable | Required | Description |
    | ---- | :-: | ---- |
    | `AZURE_FUNCTIONAPP_NAME` | Yes | Your function app name in Azure |
    | `REGISTRY` | Yes | Your container registry login server (for example, `contoso.azurecr.io`) |
    | `NAMESPACE` | Yes | The namespace/repository in your registry |
    | `IMAGE` | Yes | The container image name |
    | `TAG` | Yes | The image tag (for example, `${{ github.sha }}`) |

    ---

1. The OIDC templates already include the `azure/login` step with OIDC authentication. Verify that the `secrets.AZURE_CLIENT_ID`, `secrets.AZURE_TENANT_ID`, and `secrets.AZURE_SUBSCRIPTION_ID` references match the [repository secrets you created](#add-credentials-to-github).

1. Add this new YAML file in the `/.github/workflows/` path in your repository.
