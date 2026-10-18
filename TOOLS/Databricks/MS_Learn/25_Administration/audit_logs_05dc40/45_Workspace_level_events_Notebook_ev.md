---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/45_Workspace_level_events_Notebook_ev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Notebook events

[← Workspace-level events - Databricks SQL events](<44_Workspace_level_events_Databricks.md>) · [Workspace-level events - Git folder events →](<46_Workspace_level_events_Git_folder.md>) · section 45/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 45/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [notebooks](<../../20_Notebooks/notebooks.md>).

These events are logged under the `service_name` of `notebook`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `attachNotebook` | A notebook is attached to a cluster. Also emitted when the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>) is attached to a SQL warehouse. | - `path` - `clusterId` - `notebookId` |
| `cloneNotebook` | A user clones a notebook. | - `notebookId` - `path` - `clonedNotebookId` - `destinationPath` |
| `createFolder` | A user system folder (for example, a home folder or trash folder) is auto-created. | - `path` |
| `createNotebook` | A notebook is created. | - `notebookId` - `path` |
| `deleteFolder` | A notebook folder is deleted. | - `path` |
| `deleteNotebook` | A notebook is deleted. | - `notebookId` - `notebookName` - `path` |
| `deleteRepo` | A repository is deleted. | - `path` |
| `detachNotebook` | A notebook is detached from a cluster. Also emitted when the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>) is detached from a SQL warehouse. | - `notebookId` - `clusterId` - `path` |
| `downloadLargeResults` | A user downloads query results too large to display in the notebook. Also emitted when the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>) is used to download query results. | - `notebookId` - `notebookFullPath` - `commandId` - `fileType` |
| `downloadPreviewResults` | A user downloads query results from a notebook or the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>). Also emitted when a user views a previous result in execution history. If the log is from a view, `fileType` is set to `json`. | - `notebookId` - `notebookFullPath` - `commandId` - `fileType` - `statementId`: Only emitted when a user views a previous result in execution history. |
| `importNotebook` | A user imports a notebook. | - `path` - `workspaceExportFormat` |
| `modifyNotebook` | A notebook is modified. | - `notebookId` - `path` |
| `moveFolder` | A notebook folder is moved from one location to another. | - `oldPath` - `newPath` - `folderId` |
| `moveNotebook` | A notebook is moved from one location to another. | - `newPath` - `oldPath` - `notebookId` |
| `openNotebook` | A user opens a notebook using the UI. | - `notebookId` - `path` |
| `renameFolder` | A notebook folder is renamed. | - `folderId` - `newName` - `oldName` - `parentPath` |
| `renameNotebook` | A notebook is renamed. | - `newName` - `oldName` - `parentPath` - `notebookId` |
| `restoreFolder` | A deleted folder is restored. | - `path` |
| `restoreNotebook` | A deleted notebook is restored. | - `path` - `notebookId` - `notebookName` |
| `restoreRepo` | A deleted repository is restored. | - `path` |
| `runCommand` | Available when [verbose audit logs](<../verbose_logs.md>) are enabled. Emitted after Databricks runs a command in a notebook or the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>). A command corresponds to a cell in a notebook or the query text in the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>). `executionTime` is measured in seconds. | - `notebookId` - `executionTime` - `status` - `commandId` - `commandText` - `commandLanguage` |
| `submitCommand` | Generated when a command is submitted for execution in a notebook or the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>). A command corresponds to a cell in a notebook or the query text in the [new SQL editor](<../../09_Data_warehousing/sql_editor.md>). | - `notebookId` - `commandId` - `clusterId` - `commandLanguage` - `commandText` (only available when [verbose audit logs](<../verbose_logs.md>) are enabled) |
| `takeNotebookSnapshot` | Notebook snapshots are taken when either the job service or mlflow is run. | - `path` |
