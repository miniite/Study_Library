---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Audit log system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/audit-logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use the audit log system table to gain insights and observability in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This article outlines the audit log table schema and has sample queries you can use with the audit log system table to answer common account activity questions. For information on audit log events, see [Diagnostic log reference](<audit_logs_05dc40/_index.md>).

**Table path**: This system table is located at `system.access.audit`.

## Audit log considerations

- Most audit logs are only available in the region of the workspace.
- Account-level audit logs record `workspace_id` as `0`.
- When you delete a workspace, Azure Databricks removes that workspace's audit events that are older than 14 days from `system.access.audit`.
- If the `__databricks_internal` catalog appears in audit events or other system tables, it is a reserved catalog that Azure Databricks uses to store internal state. See [The `__databricks_internal` catalog](<../06_Data_guides/catalogs.md#databricks-internal>).
- For some events, keys in `request_params` that contain SQL definitions are omitted unless you are an account admin or a member of the `databricks_pii_access` group. See [Access masked request parameters](#request-params-masking).

## Audit log system table schema

The audit log system table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | ID of the account | `23e22ba4-87b9-4cc2-9770-d10b894bxx` |
| `workspace_id` | string | ID of the workspace | `1234567890123456` |
| `version` | string | Audit log schema version | `2.0` |
| `event_time` | timestamp | Timestamp of the event. Timezone information is recorded at the end of the value with `+00:00` representing UTC timezone. | `2023-01-01T01:01:01.123+00:00` |
| `event_date` | date | Calendar date the action took place. To improve query performance, filter on `event_date` rather than `event_time`. | `2023-01-01` |
| `source_ip_address` | string | IP address where the request originated | `10.30.0.242` |
| `user_agent` | string | Origination of request | `Apache-HttpClient/4.5.13 (Java/1.8.0_345)` |
| `session_id` | string | ID of the session where the request came from | `123456789` |
| `user_identity` | struct | Identity of user initiating request | `{"email": "user@domain.com",` `"subjectName": null}` |
| `service_name` | string | Service name initiating request | `unityCatalog` |
| `action_name` | string | Category of the event captured in audit log | `getTable` |
| `request_id` | string | ID of request | `ServiceMain-4529754264` |
| `request_params` | map | Map of key values containing all the request parameters. Depends on request type. For some events, keys that contain SQL definitions are omitted unless you are an account admin or a member of the `databricks_pii_access` group. See [Access masked request parameters](#request-params-masking). | `[["full_name_arg", "user.chat.messages"],` `["workspace_id", "123456789"],` `["metastore_id", "123456789"]]` |
| `response` | struct | Struct of response return values | `{"statusCode": 200, "errorMessage": null,` `"result": null}` |
| `audit_level` | string | Workspace or account level event | `ACCOUNT_LEVEL` |
| `event_id` | string | ID of the event | `34ac703c772f3549dcc8671f654950f0` |
| `identity_metadata` | struct | Identities involved in the action, including `run_by` and `run_as`. See [Identity metadata reference](#identity-metadata) and [Auditing group dedicated compute activity](<../18_Compute/group_access.md#audit-group>). | `{"run_by": "example@email.com",` `"run_as": "example@email.com"}` |

## Identity metadata reference

The `identity_metadata` struct has the following schema:

```json
{
  "run_by": "string",
  "run_as": "string",
  "run_by_display_name": "string",
  "run_as_display_name": "string",
  "acting_resource": "string",
  "acting_resource_type": "string",
  "acting_resource_display_name": "string"
}
```

The struct captures the identities involved in an action:

- `run_by` is the identity that initiated the event, and `run_as` is the identity used for authorization. `run_by_display_name` and `run_as_display_name` are their human-readable display names.
- `acting_resource`, `acting_resource_type`, and `acting_resource_display_name` are populated when a resource acts on behalf of a user, such as an OAuth app. `acting_resource` is the resource path, `acting_resource_type` is the type of resource, and `acting_resource_display_name` is its human-readable name (for an OAuth app, the name of the app).

The `acting_resource` path takes one of the following forms:

- `accounts/<account_id>/published-app-client-ids/<client_id>` when the actor is a published OAuth app, for example `databricks-cli`.
- `accounts/<account_id>/oauth2/custom-app-integrations/<client_id>` when the actor is a customer OAuth app, where `<client_id>` is a UUID.

## Access masked request parameters

Some audit events store SQL definitions in `request_params`. Those keys are omitted unless you are an account admin or a member of the `databricks_pii_access` account-level group:

- `function_info`
- `view_definition`
- `definition_json`
- `managed_definition`

Other keys in `request_params` and all other columns are unchanged. Access to unmasked values uses the `databricks_pii_access` group. To create the group and manage its membership and permissions, see [Create and manage the `databricks_pii_access` group](<manage_groups/_index.md>).
