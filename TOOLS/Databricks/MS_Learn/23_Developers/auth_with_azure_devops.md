---
id: "TOOLS/Databricks/MS_Learn/23_Developers/auth_with_azure_devops"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/auth-with-azure-devops"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure DevOps on Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/auth-with-azure-devops)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure your Azure DevOps pipelines to provide authentication for Databricks CLI commands and API calls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/auth-with-azure-devops](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/auth-with-azure-devops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to configure your [Azure DevOps](https://learn.microsoft.com/en-us/azure/devops) pipelines to authenticate the Databricks CLI and make API calls to Azure Databricks.

## Prerequisites

Complete these steps before you configure Azure DevOps authentication:

1. Create the service principal in Azure and add it to your Azure Databricks workspace with appropriate permissions. Without this step, authentication fails even if your pipeline is configured correctly.

   For Microsoft Entra ID managed service principals, create a Microsoft Entra ID application in Azure, then add it to your workspace. See [Service principals](<../25_Administration/service_principals.md>) and [Manage service principals](<../25_Administration/manage_service_principals/_index.md>).
2. Add a step to your pipeline to install the Databricks CLI on the agent:

   ```yaml
   - script: |
       curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
     displayName: 'Install Databricks CLI'
   ```

   Tip

   To pin the CLI installation to a specific version instead of using the latest, replace `main` with a version tag (for example, `v0.224.0`).

## Choose an authentication method

Azure DevOps manages authentication through [service connections](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/service-endpoints). Access them in the Azure DevOps portal under **Project settings** > **Service connections**.

![Select Service connections under Project settings in Azure DevOps](<../_media/ado_service_connections_4e2fe5_fe4cc7.png>)

To authenticate the Databricks CLI, use the **Azure Resource Manager** service connection type with one of these methods:

| Method | Description | Best for |
| --- | --- | --- |
| **Workload identity federation** (recommended) | Uses OpenID Connect (OIDC) to acquire tokens. Requires configuring Azure DevOps-generated issuer and subject identifier with your service principal. | Secure, secret-free authentication |
| **Service principal with client secret** | Uses a client ID and secret to generate short-lived OAuth tokens. Requires generating a secret for the service principal. | Scenarios requiring shared credentials across tasks |
| **Managed identity** | Uses the identity assigned to the VM or container running the pipeline. Only applicable for self-hosted runners. See the [Azure documentation](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure#create-an-azure-resource-manager-service-connection-to-a-vm-that-uses-a-managed-identity). | Self-hosted runners with assigned identities |

Note

Use workload identity federation when possible. It doesn't rely on secrets, so it's more secure than other methods. It works automatically with the `AzureCLI@2` task without manual configuration. See [Create a service connection that uses workload identity federation](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure).

## Configure Azure CLI authentication

The Databricks CLI uses Azure CLI for authentication by default. All Databricks CLI commands must run inside an `AzureCLI@2` task, which means each task authenticates independently. This introduces some latency but requires minimal configuration.

```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: <your-service-connection-name>
    useGlobalConfig: true
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      export DATABRICKS_HOST=https://adb-<workspace-id>.<region>.azuredatabricks.net
      databricks bundle deploy
```

Update these values:

- `azureSubscription`: The name of your Azure Resource Manager service connection.
- `useGlobalConfig`: Required. Ensures subprocesses spawned by `databricks bundle` commands can access the authenticated session.
- `DATABRICKS_HOST`: Set this if it's not already defined in your bundle configuration or a previous step.

## Configure client secret authentication

Use a client secret when you need to share credentials across multiple tasks or when Azure CLI authentication adds too much latency.

This approach retrieves authentication details from the service connection in one task, then exports them as job-scoped environment variables for subsequent tasks.

```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: <your-service-connection-name>
    addSpnToEnvironment: true
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      echo "##vso[task.setvariable variable=ARM_CLIENT_ID]${servicePrincipalId}"
      echo "##vso[task.setvariable variable=ARM_CLIENT_SECRET]${servicePrincipalKey}"
      echo "##vso[task.setvariable variable=ARM_TENANT_ID]${tenantId}"

- script: |
    export DATABRICKS_HOST=https://adb-<workspace-id>.<region>.azuredatabricks.net
    databricks bundle deploy
```

Note:

- The `addSpnToEnvironment` key exposes `servicePrincipalId`, `servicePrincipalKey`, and `tenantId` to the inline script.
- The `##vso` commands promote task-scoped variables to job-scoped variables that the Databricks CLI automatically recognizes.
- By default, `ARM_CLIENT_SECRET` is accessible to all subsequent steps. To restrict access, add `issecret=true` to the variable definition, then explicitly pass it to each step that needs it. The secret is masked in logs regardless of this setting.

For a complete example, see [Authorize a Microsoft Entra service principal to access Git folders](<automate_with_ms_entra.md>).

## Configure managed identity authentication

Managed identity authentication relies on the VM or container configuration rather than pipeline tasks. This method doesn't require the `AzureCLI@2` task.

```yaml
- script: |
    export DATABRICKS_AZURE_RESOURCE_ID=/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Databricks/workspaces/<workspace-name>
    export ARM_CLIENT_ID=<managed-identity-client-id>
    export ARM_USE_MSI=true
    export DATABRICKS_HOST=https://adb-<workspace-id>.<region>.azuredatabricks.net
    databricks current-user me
```

Update these values:

- `DATABRICKS_AZURE_RESOURCE_ID`: Find this value under **Properties** for your workspace in the Azure portal.
- `ARM_CLIENT_ID`: The client ID of the managed identity.
- `DATABRICKS_HOST`: Optional. If not set, the value is inferred from `DATABRICKS_AZURE_RESOURCE_ID`.

The managed identity must have the **Contributor** role on the Azure Databricks workspace.

## Additional resources

- [Authenticate with the Azure CLI](<azure_cli/_index.md>)
- [Authenticate with Microsoft Entra service principals](<azure_sp/_index.md>)
- [Authorize a Microsoft Entra service principal to access Git folders](<automate_with_ms_entra.md>)
