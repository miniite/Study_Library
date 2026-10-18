---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/28_Workspace_level_events_Uniform_Ice"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Uniform Iceberg REST API events

[← Workspace-level events - Discover Page events](<27_Workspace_level_events_Discover_Pa.md>) · [Workspace-level events - Predictive optimization events →](<29_Workspace_level_events_Predictive.md>) · section 28/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 28/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. These events are logged when users interact with managed Apache Iceberg tables using an external Iceberg-compatible engine that supports the Iceberg REST Catalog API.

These events are logged under the `service_name` of `uniformIcebergRestCatalog`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `config` | User gets a catalog configuration. | - `http_method` - `http_path` |
| `createNamespace` | User creates a namespace, with an optional set of properties. | - `http_method` - `http_path` |
| `createTable` | User creates a new Iceberg table. | - `http_method` - `http_path` |
| `deleteNamespace` | User deletes an existing namespace. | - `http_method` - `http_path` |
| `deleteTable` | User deletes an existing table. | - `http_method` - `http_path` |
| `getNamespace` | User gets properties of a namespace. | - `http_method` - `http_path` |
| `listNamespaces` | User makes a call to list all namespaces at a specified level. | - `http_method` - `http_path` |
| `listTables` | User lists all tables under a given namespace. | - `http_method` - `http_path` |
| `loadTableCredentials` | User loads vended credentials for a table from the catalog. | - `http_method` - `http_path` |
| `loadTable` | User loads a table from the catalog. | - `http_method` - `http_path` |
| `loadView` | User loads a view from the catalog. | - `http_method` - `http_path` |
| `namespaceExists` | User checks if a namespace exists. | - `http_method` - `http_path` |
| `renameTable` | User renames an existing table. | - `http_method` - `http_path` |
| `reportMetrics` | User sends a metrics report. | - `http_method` - `http_path` |
| `tableExists` | User checks if a table exists within a given namespace. | - `http_method` - `http_path` |
| `updateNamespaceProperties` | User updates properties for a namespace. | - `http_method` - `http_path` |
| `updateTable` | User updates table metadata. | - `http_method` - `http_path` |
| `viewExists` | User checks if a view exists within a given namespace. | - `http_method` - `http_path` |
