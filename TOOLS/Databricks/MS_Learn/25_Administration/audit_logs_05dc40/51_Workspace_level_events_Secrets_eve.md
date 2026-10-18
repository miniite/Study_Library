---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/51_Workspace_level_events_Secrets_eve"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Secrets events

[← Workspace-level events - Workspace events](<50_Workspace_level_events_Workspace_e.md>) · [Workspace-level events - SSH events →](<52_Workspace_level_events_SSH_events.md>) · section 51/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 51/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [secrets](https://docs.databricks.com/api/workspace/secrets).

These events are logged under the `service_name` of `secrets`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createScope` | User creates a secret scope. | - `scope` - `initial_manage_principal` - `scope_backend_type` |
| `deleteAcl` | User deletes ACLs for a secret scope. | - `scope` - `principal` |
| `deleteScope` | User deletes a secret scope. | - `scope` |
| `deleteSecret` | User deletes a secret from a scope. | - `key` - `scope` |
| `getAcl` | User gets ACLs for a secret scope. | - `scope` - `principal` |
| `getSecret` | User gets a secret from a scope. | - `key` - `scope` |
| `listAcls` | User makes a call to list ACLs for a secret scope. | - `scope` |
| `listScopes` | User makes a call to list secret scopes. | none |
| `listSecrets` | User makes a call to list secrets within a scope. | - `scope` |
| `putAcl` | User changes ACLs for a secret scope. | - `scope` - `principal` - `permission` |
| `putSecret` | User adds or edits a secret within a scope. | - `string_value` - `key` - `scope` |
