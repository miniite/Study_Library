---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_log_delivery"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure diagnostic log delivery

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure audit log delivery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks recommends using the audit log system table (`system.access.audit`) to access your account's audit logs. See [Audit log system table reference](<../audit_logs.md>). Databricks highly discourages you from moving this data outside the platform because it can expose sensitive data and put your deployment at risk. Due to the nature of audit log contents, you are reminded that you are responsible to maintain the security, and prevent misuse, of any exported audit logs.

This article describes how to enable diagnostic log delivery for your Azure Databricks workspaces.

Note

Diagnostic logs require the [Premium plan](https://databricks.com/product/pricing/platform-addons).

1. Log in to the Azure portal as an Owner, Contributor, or as a user with a custom role with the `Microsoft.Databricks/workspaces/assignWorkspaceAdmin/action` permission for the Azure Databricks workspace. Then click your Azure Databricks service resource.
2. In the Monitoring section of the sidebar, click the **Diagnostic settings** tab.
3. Click **Turn on diagnostics**.

   ![Azure Databricks turn on diagnostics](<../../_media/azure_diagnostic_settings_408cac_8663d8.png>)
4. On the Diagnostic settings page, provide the following configuration:

   **Name**

   Enter a name for the logs to create.

   **Archive to a storage account**

   To use this option, you need an existing storage account to connect to. To create a new storage account in the portal, see [Create a storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-create-storage-account) and follow the instructions to create an Azure Resource Manager, general-purpose account. Then return to this page in the portal to select your storage account. It might take a few minutes for newly created storage accounts to appear in the drop-down menu. For information about additional costs incurred by writing to a storage account, see [Azure Storage pricing](https://azure.microsoft.com/pricing/details/storage/).

   **Stream to an event hub**

   To use this option, you need an existing Azure Event Hubs namespace and event hub to connect to. To create an Event Hubs namespace, see [Create an Event Hubs namespace and an event hub by using the Azure portal](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-create). Then return to this page in the portal to select the Event Hubs namespace and policy name. For information about additional costs incurred by writing to an event hub, see [Azure Event Hubs pricing](https://azure.microsoft.com/pricing/details/event-hubs/).

   **Send to Log Analytics**

   To use this option, either use an existing Log Analytics workspace or create a new one by following the steps to [Create a new workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/learn/quick-collect-azurevm) in the portal. For information about additional costs incurred by sending logs to Log Analytics, see [Azure Monitor pricing](https://azure.microsoft.com/pricing/details/monitor/).

   ![Azure Databricks Diagnostics settings](<../../_media/azure_diagnostic_settings2_19d921_21af09.png>)
5. Choose the services you want diagnostic logs for.
6. Select **Save**.
7. If you receive an error that says “Failed to update diagnostics for `<workspace name>`. The subscription `<subscription id>` is not registered to use microsoft.insights,” follow the [Troubleshoot Azure Diagnostics](https://learn.microsoft.com/en-us/azure/log-analytics/log-analytics-azure-storage) instructions to register the account and then retry this procedure.
8. If you want to change how your diagnostic logs are saved at any point in the future, return to this page to modify the diagnostic log settings for your account.

Note

If you want to set storage retention policies, configure an [Azure lifecycle management policy](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-policy-configure).

## Sections (read in order)

1. [Enable logging using PowerShell](<01_Enable_logging_using_PowerShell.md>)
2. [Diagnostic log example schema](<02_Diagnostic_log_example_schema.md>)
