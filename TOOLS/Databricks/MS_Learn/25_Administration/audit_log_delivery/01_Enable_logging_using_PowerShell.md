---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_log_delivery/01_Enable_logging_using_PowerShell"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure diagnostic log delivery - Enable logging using PowerShell

[← overview](<_index.md>) · [Diagnostic log example schema →](<02_Diagnostic_log_example_schema.md>) · section 1/2 of [Configure diagnostic log delivery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to configure audit log delivery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Start an Azure PowerShell session and sign in to your Azure account with the following command:

   ```powershell
    Connect-AzAccount
   ```

   To sign in to your Azure account with a user account or service principal, see [Authenticate with Azure PowerShell](<../../23_Developers/azure_powershell_login.md>).

   If you do not have Azure Powershell installed already, use the following commands to install Azure PowerShell.

   ```powershell
    Install-Module -Name Az -AllowClobber
   ```
2. In the pop-up browser window, enter your Azure account user name and password. Azure PowerShell gets all of the subscriptions that are associated with this account, and by default, uses the first one.

   If you have more than one subscription, you might have to specify the specific subscription that was used to create your Azure Key Vault. To see the subscriptions for your account, type the following command:

   ```powershell
   Get-AzSubscription
   ```

   To specify the subscription that's associated with the Azure Databricks account that you're logging, type the following command:

   ```powershell
   Set-AzContext -SubscriptionId <subscription ID>
   ```
3. Set your Log Analytics resource name to a variable named `logAnalytics`, where `ResourceName` is the name of the Log Analytics workspace.

   ```powershell
   $logAnalytics = Get-AzResource -ResourceGroupName <resource group name> -ResourceName <resource name> -ResourceType "Microsoft.OperationalInsights/workspaces"
   ```
4. Set the Azure Databricks service resource name to a variable named `databricks`, where `ResourceName` is the name of the Azure Databricks service.

   ```powershell
   $databricks = Get-AzResource -ResourceGroupName <your resource group name> -ResourceName <your Azure Databricks service name> -ResourceType "Microsoft.Databricks/workspaces"
   ```
5. To enable logging for Azure Databricks, use the **New-AzDiagnosticSetting** cmdlet with variables for the new storage account, Azure Databricks service, and the category to enable for logging. Run the following command and set the `-Enabled` flag to `$true`:

   ```powershell
   New-AzDiagnosticSetting -ResourceId $databricks.ResourceId -WorkspaceId $logAnalytics.ResourceId -Enabled $true -name "<diagnostic setting name>" -Category <comma separated list>
   ```

## Enable logging by using Azure CLI

1. Open PowerShell.
2. Use the following command to connect to your Azure account:

   ```powershell
   az login
   ```

   To connect with a user account or service principal, see [Sign in with the Azure CLI](<../../23_Developers/azure_cli_login.md>).
3. Run the following diagnostic setting command:

   ```powershell
   az monitor diagnostic-settings create --name <diagnostic name>
   --resource-group <log analytics workspace resource group>
   --workspace <log analytics name or object ID>
   --resource <target resource object ID>
   --logs '[
   {
    \"category\": <category name>,
     \"enabled\": true
   }
   ]'
   ```

## REST API

Use the [LogSettings](https://learn.microsoft.com/en-us/rest/api/monitor/diagnosticsettings/createorupdate) API.

### Request

```
PUT https://management.azure.com/{resourceUri}/providers/microsoft.insights/diagnosticSettings/{name}?api-version=2017-05-01-preview
```

### Request body

```json
{
  "properties": {
    "workspaceId": "<log analytics resourceId>",
    "logs": [
      {
        "category": "<category name>",
        "enabled": true,
        "retentionPolicy": {
          "enabled": false,
          "days": 0
        }
      }
    ]
  }
}
```

## Diagnostic log latency

After logging is enabled for your account, Azure Databricks automatically sends diagnostic logs to your delivery location. Logs are typically available within 15 minutes of activation. Azure Databricks auditable events typically appear in diagnostic logs within 15 minutes in Azure Commercial regions.

SSH login logs are delivered with high latency.

Note

While most logs are expected to be delivered within 15 minutes, Azure Databricks does not guarantee a time frame for log delivery.

## Diagnostic log schema considerations

- If actions take a long time, the request and response are logged separately but the request and response pair have the same `requestId`.
- Automated actions, such as resizing a cluster due to autoscaling or launching a job due to scheduling, are performed by the user `System-User`.
- The `requestParams` field is subject to truncation. If the size of its JSON representation exceeds 100 KB, values are truncated and the string `... truncated` is appended to truncated entries. In rare cases where a truncated map is still larger than 100 KB, a single `TRUNCATED` key with an empty value is present instead.
