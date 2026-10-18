---
id: "TOOLS/Databricks/MS_Learn/25_Administration/verbose_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/verbose-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable verbose audit logs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/verbose-logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable verbose audit logs in your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/verbose-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/verbose-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Verbose audit logs are additional records generated whenever a query or command is run in your workspace. These logs record the text of each command or query. By default, these logs are not enabled in workspaces.

To enable or disable verbose audit logs, do the following:

1. As a workspace admin, go to the Azure Databricks [admin settings page](<admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. Next to **Verbose Audit Logs**, enable or disable the feature.

When you enable or disable verbose logging, an auditable event is emitted in the category `workspace` with action `workspaceConfKeys`. The `workspaceConfKeys` request parameter is `enableVerboseAuditLogs`. The request parameter `workspaceConfValues` is `true` (feature enabled) or `false` (feature disabled).

## Verbose audit log events

When you configure verbose audit logs, your logs include the following additional events and request parameters:

| Service | Action name | Description | Request parameters |
| --- | --- | --- | --- |
| `notebook` | `runCommand` | Emitted after an interactive user runs a command in a notebook. A command corresponds to a cell in a notebook. | - `notebookId` - `executionTime` - `status` - `commandId` - `commandText` |
| `jobs` | `runCommand` | Emitted after a command in a notebook is executed by a job run. A command corresponds to a cell in a notebook. | - `jobId` - `runId` - `notebookId` - `executionTime` - `status` - `commandId` - `commandText` |
| `databrickssql` | `commandSubmit` | Runs when a command is submitted to Databricks SQL. | - `commandText` - `warehouseId` - `commandId` |
| `databrickssql` | `commandFinish` | Runs when a command completes, or a command is cancelled. | - `warehouseId` - `commandId` |

Additionally, the `notebook` `submitCommand` event includes the `commandText` request parameter only when verbose audit logs are enabled. See [Notebook events](<audit_logs_05dc40/_index.md>).

Check the `response` field for additional information related to the command result:

- `statusCode` - The HTTP response code. This will be an error 400 if it is a general error.
- `errorMessage` - Error message.

  Note

  In some cases, for certain long-running commands, the `errorMessage` field might not be populated on failure.
- `result`: *This field is empty*.
