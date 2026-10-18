---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_continuous_deployment/05_Enable_basic_authentication_for_de"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous deployment for Azure Functions - Enable basic authentication for deployments

[← Enable continuous deployment during app creation](<04_Enable_continuous_deployment_durin.md>) · [overview ↑](<_index.md>) · section 5/5 of [Continuous deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to continuously deploy Azure Functions projects by using the CI/CD workflow supported by your hosting plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section applies only to deployment methods that use the App Service deployment endpoint.

In some cases, your function app is created with basic authentication access to the deployment endpoint disabled. This condition blocks publishing by all methods that can't use Microsoft Entra identities to access the deployment endpoint. The publishing impacts of disabling basic authentication for the deployment endpoint are detailed in [Deploy without basic authentication](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-basic-auth-disable#deploy-without-basic-authentication).

> **Important**
> When you use basic authentication, credentials are sent in clear text. To protect these credentials, you must only access the deployment endpoint over an encrypted connection (HTTPS) when using basic authentication. For more information, see [Secure deployment](<../../07_Security_Monitoring_and_Troubleshooting/security_concepts/19_Secure_deployment.md#secure-deployment>).

To enable basic authentication for the deployment endpoint:

**Azure portal**

1. In the [Azure portal](https://portal.azure.com), go to your function app.

1. On the app's left menu, select **Settings** > **Configuration** > **General settings**.

1. Set **SCM Basic Auth Publishing Credentials** to **On**, and then select **Save**.

**Azure CLI**

Use Azure CLI to turn on basic authentication. Run the [`az resource update`](https://learn.microsoft.com/en-us/cli/azure/resource#az-resource-update) command to update the resource that controls the deployment endpoint.

```azure-cli
az resource update --resource-group <RESOURCE_GROUP> --name scm --namespace Microsoft.Web --resource-type basicPublishingCredentialsPolicies --parent sites/<APP_NAME> --set properties.allow=true
```

In this command, replace the placeholders with your resource group name and app name.

---

SCM basic authentication doesn't apply to Flex Consumption package deployments. By default, Azure Pipelines uses a Microsoft Entra bearer token from its required Azure service connection; workload identity federation is recommended. For GitHub Actions, use the recommended OpenID Connect (OIDC) authentication. These methods avoid SCM publishing credentials and are more secure than basic authentication.

This basic authentication setting doesn't apply to Functions on Azure Container Apps. Configure authentication between your CI/CD provider, container registry, and container app instead.

## Next steps

> [!div class="nextstepaction"]
> [Best practices for Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/_index.md>)
