---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/31_Workspace_level_events_DBFS_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - DBFS events

[← Workspace-level events - Lakehouse Replay events](<30_Workspace_level_events_Lakehouse_R.md>) · [Workspace-level events - Files events →](<32_Workspace_level_events_Files_event.md>) · section 31/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [DBFS](<../../06_Data_guides/dbfs.md>).

There are two types of DBFS events: API calls and operational events.

#### DBFS API events

These audit events are only logged when written through the [DBFS REST API](https://docs.databricks.com/api/workspace/dbfs).

These events are logged under the `service_name` of `dbfs`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `addBlock` | User appends a block of data to the stream. This is used in conjunction with dbfs/create to stream data to DBFS. | - `handle` - `data_length` |
| `close` | User closes a stream specified by the input handle. | - `handle` |
| `create` | User opens a stream to write a file to DBFS. | - `path` - `bufferSize` - `overwrite` |
| `delete` | User deletes the file or directory from DBFS. | - `recursive` - `path` |
| `getStatus` | User gets information for a file or directory. | - `path` |
| `mkdirs` | User creates a new DBFS directory. | - `path` |
| `move` | User moves a file from one location to another location within DBFS. | - `dst` - `source_path` - `src` - `destination_path` |
| `put` | User uploads a file through the use of a multipart form post to DBFS. | - `path` - `overwrite` |
| `read` | User reads the contents of a file. | - `path` - `offset` - `length` |

#### DBFS operational events

These audit events occur at the compute plane.

These events are logged under the `service_name` of `dbfs`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `mount` | User creates a mount point at a certain DBFS location. | - `mountPoint` - `owner` |
| `unmount` | User removes a mount point at a certain DBFS location. | - `mountPoint` |
