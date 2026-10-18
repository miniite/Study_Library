---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_rollback_deployments/03_Prepare_your_deployment_to_manage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover from a bad Flex Consumption plan app deployment - Prepare your deployment to manage app settings

[← Prerequisites](<02_Prerequisites.md>) · [Roll back a deployment →](<04_Roll_back_a_deployment.md>) · section 3/5 of [Recover from a bad Flex Consumption plan app deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to recover from a bad deployment to an app running in the Flex Consumption plan by rolling back or rolling forward through your deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments](https://learn.microsoft.com/en-us/azure/azure-functions/functions-rollback-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can perform a complete rollback, you must put your app settings in source control and apply them as part of your deployment. While this approach lets you recover both code and configuration in a single re-run, it requires extra steps, such as applying settings, waiting for restarts, and cleaning up undeclared values. 

> **Tip**
> When your deployment doesn't include settings, you can only roll back the deployed code but not the configuration.

This section details two approaches for managing app settings as part of your deployment:

| Approach | [In the workflow (Azure CLI)](#configure-app-settings-in-the-workflow) | [In the service definition (Bicep)](#define-settings-in-a-bicep-deployment) |
| --- | --- | --- |
| **How it works** | Deployment steps apply settings from a JSON file using `az functionapp config appsettings`, then remove undeclared settings | Bicep template declares settings in `siteConfig.appSettings`; ARM replaces the entire collection on deploy |
| **Complexity** | Moderate. JSON file plus extra CLI steps in your workflow | Higher. Requires Bicep knowledge |
| **Drift detection** | No | Yes (`what-if`) |
| **Best for** | Getting started, small teams | Production-ready, multi-environment, complex infrastructure |

For more general information about app settings, see [App settings reference for Azure Functions](<../../11_Reference/functions_app_settings/_index.md>).

### App settings considerations

Pay attention to these considerations when working with programmatic configuration of app settings.

> **Important**
> Failure to include all required settings by using either approach can break your deployed app.  

- Both approaches in this section treat your settings file as the complete desired state. They remove any app settings not declared in the file from the app on every deployment. Always include all required settings to avoid breaking your app.

- Treat `app-settings.json` and Bicep file template changes with the same scrutiny as code changes. Review settings changes in pull requests to catch configuration errors before they reach production.

- For optimal security, follow these guidelines for your connections:

    - **Use managed identity connections wherever possible.** Set up [identity-based connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>) for host storage (`AzureWebJobsStorage`), deployment storage, and trigger/binding connections. For more information, see [Configure deployment settings](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/12_Configure_deployment_settings.md#configure-deployment-settings>).
     
        - **Use Key Vault references when secrets are unavoidable.** Key Vault securely stores your secrets. Instead of storing secrets directly, you can use a reference to securely access the required secret at runtime. For more information, see [Use Key Vault references](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references).

- When you use CI/CD, each change to either your app settings or your code triggers a separate [site update](<../flex_consumption_site_updates/_index.md>). By default, this deployment process produces at least two site updates: first when settings are applied and then when code is deployed. For zero downtime deployments, instead use a _rolling update_ strategy, where instances are drained and replaced in batches. For more information, see [Site updates in the Flex Consumption plan](<../flex_consumption_site_updates/_index.md>).

### Configure app settings in the workflow

Use these basic steps to add an app settings configuration file to your project deployment:

1. Create a JSON file in your repository, such as in `infra/app-settings.json`. This file must include all required app settings in a JSON format that looks like the following example:

    ```json
    [
      {
        "name": "FUNCTIONS_EXTENSION_VERSION",
        "value": "~4"
      },
      {
        "name": "FUNCTIONS_WORKER_RUNTIME",
        "value": "dotnet-isolated"
      },
      {
        "name": "APPLICATIONINSIGHTS_CONNECTION_STRING",
        "value": "InstrumentationKey=00000000-..."
      },
      {
        "name": "AzureWebJobsStorage__blobServiceUri",
        "value": "https://mystorageaccount.blob.core.windows.net"
      },
      {
        "name": "AzureWebJobsStorage__queueServiceUri",
        "value": "https://mystorageaccount.queue.core.windows.net"
      },
      {
        "name": "AzureWebJobsStorage__tableServiceUri",
        "value": "https://mystorageaccount.table.core.windows.net"
      },
      {
        "name": "MyFeatureFlag",
        "value": "true"
      },
      {
        "name": "ServiceBus__fullyQualifiedNamespace",
        "value": "my-namespace.servicebus.windows.net"
      }
    ]
    ```

1. In your specific deployment definition, add steps that apply the settings before the code deployment occurs, with a 30-second pause between them.

The following sections provide specific deployment examples using both approaches. 

### Example: app-settings.json deployment

This deployment example shows how to configure your deployment to include configuration. Choose the tab that matches your CI/CD method. 

**GitHub Actions**

Add the following steps to the `deploy` job in your workflow. Add `actions/checkout@v4` to the `deploy` job so `infra/app-settings.json` is available, and add `RESOURCE_GROUP` to your workflow-level `env` block. The steps apply settings first, wait for the restart, deploy code, then clean up undeclared settings.

```yaml
  deploy:
    needs: build
    steps:
      - name: 'Checkout repository'
        uses: actions/checkout@v4

      - name: 'Download artifact from build job'
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.BUILD_ARTIFACT_NAME }}
          path: ./downloaded-artifact

      - name: 'Log in to Azure'
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: 'Apply app settings'
        run: |
          az functionapp config appsettings set \
            --name ${{ env.AZURE_FUNCTIONAPP_NAME }} \
            --resource-group ${{ env.RESOURCE_GROUP }} \
            --settings @infra/app-settings.json

      - name: 'Wait for settings restart'
        run: sleep 30

      - name: 'Deploy code'
        uses: Azure/functions-action@v1
        with:
          app-name: ${{ env.AZURE_FUNCTIONAPP_NAME }}
          package: ./downloaded-artifact

      - name: 'Remove undeclared app settings'
        run: |
          DESIRED=$(jq -r '.[].name' infra/app-settings.json)
          CURRENT=$(az functionapp config appsettings list \
            --name ${{ env.AZURE_FUNCTIONAPP_NAME }} \
            --resource-group ${{ env.RESOURCE_GROUP }} \
            --query "[].name" -o tsv)
          TO_DELETE=""
          for setting in $CURRENT; do
            if ! echo "$DESIRED" | grep -qx "$setting"; then
              TO_DELETE="$TO_DELETE $setting"
            fi
          done
          if [ -n "$TO_DELETE" ]; then
            az functionapp config appsettings delete \
              --name ${{ env.AZURE_FUNCTIONAPP_NAME }} \
              --resource-group ${{ env.RESOURCE_GROUP }} \
              --setting-names $TO_DELETE
          fi
```

The `azure/login@v2` step in the OIDC-based workflow provides the authentication needed for the `az cli` commands.

**Azure Pipelines**

Add the following tasks to the deploy stage in your pipeline. The tasks apply settings first, wait for the restart, deploy code (using `AzureFunctionApp@2`), and then clean up undeclared settings.

```yaml
- task: AzureCLI@2
  displayName: 'Apply app settings'
  inputs:
    azureSubscription: '$(SERVICE_CONNECTION)'
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      az functionapp config appsettings set \
        --name $(FUNCTION_APP_NAME) \
        --resource-group $(RESOURCE_GROUP) \
        --settings @infra/app-settings.json

- script: sleep 30
  displayName: 'Wait for settings restart'

- task: AzureFunctionApp@2
  displayName: 'Deploy code'
  inputs:
    azureSubscription: '$(SERVICE_CONNECTION)'
    appType: 'functionAppLinux'
    isFlexConsumption: true
    appName: '$(FUNCTION_APP_NAME)'
    package: '$(System.DefaultWorkingDirectory)/build$(Build.BuildId).zip'
    deploymentMethod: 'auto'

- task: AzureCLI@2
  displayName: 'Remove undeclared app settings'
  inputs:
    azureSubscription: '$(SERVICE_CONNECTION)'
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      DESIRED=$(jq -r '.[].name' infra/app-settings.json)
      CURRENT=$(az functionapp config appsettings list \
        --name $(FUNCTION_APP_NAME) \
        --resource-group $(RESOURCE_GROUP) \
        --query "[].name" -o tsv)
      TO_DELETE=""
      for setting in $CURRENT; do
        if ! echo "$DESIRED" | grep -qx "$setting"; then
          TO_DELETE="$TO_DELETE $setting"
        fi
      done
      if [ -n "$TO_DELETE" ]; then
        az functionapp config appsettings delete \
          --name $(FUNCTION_APP_NAME) \
          --resource-group $(RESOURCE_GROUP) \
          --setting-names $TO_DELETE
      fi
```

---

### Define settings in a Bicep deployment

For IaC deployments, manage app settings directly in the Bicep template. Bicep natively replaces the entire `siteConfig.appSettings` collection on every deployment without needing a separate cleanup step. It also supports drift detection by using `what-if`.

When you update only the app settings section of your Bicep file, all other Azure resources remain unmodified during the deployment. This article doesn't cover Bicep authoring end-to-end. For complete Flex Consumption templates, see [Azure Functions infrastructure as code](<../../04_Languages_and_Development/functions_infrastructure_as_code/_index.md>).

Here's the relevant fragment of the Bicep template (the `appSettings` portion only):

```bicep
siteConfig: {
  appSettings: [
    {
      name: 'MyFeatureFlag'
      value: 'true'
    }
    {
      name: 'ServiceBus__Connection'
      value: '@Microsoft.KeyVault(SecretUri=https://my-vault.vault.azure.net/secrets/sb-conn)'
    }
  ]
}
```

Add steps to deploy the Bicep template **before** the code deployment, with a 30-second wait in between. Updating app settings through Bicep is asynchronous. The app restarts to pick up the new values, and deploying code during the restart can fail.

**GitHub Actions**

```yaml
      - name: 'Deploy infrastructure'
        run: |
          az deployment group create \
            --resource-group ${{ env.RESOURCE_GROUP }} \
            --template-file infra/main.bicep \
            --parameters appName=${{ env.AZURE_FUNCTIONAPP_NAME }}

      - name: 'Wait for settings restart'
        run: sleep 30

      - name: 'Deploy code'
        uses: Azure/functions-action@v1
        with:
          app-name: ${{ env.AZURE_FUNCTIONAPP_NAME }}
          package: ./downloaded-artifact
```

**Azure Pipelines**

```yaml
- task: AzureCLI@2
  displayName: 'Deploy infrastructure'
  inputs:
    azureSubscription: '$(SERVICE_CONNECTION)'
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      az deployment group create \
        --resource-group $(RESOURCE_GROUP) \
        --template-file infra/main.bicep \
        --parameters appName=$(FUNCTION_APP_NAME)

- script: sleep 30
  displayName: 'Wait for settings restart'

- task: AzureFunctionApp@2
  displayName: 'Deploy code'
  inputs:
    azureSubscription: '$(SERVICE_CONNECTION)'
    appType: 'functionAppLinux'
    isFlexConsumption: true
    appName: '$(FUNCTION_APP_NAME)'
    package: '$(System.DefaultWorkingDirectory)/build$(Build.BuildId).zip'
    deploymentMethod: 'auto'
```

---
