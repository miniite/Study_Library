---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/google_workspace/03_Connector_and_Lakewatch_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Google Workspace audit activity - Connector and Lakewatch schemas

[← Configure Google Workspace for ingestion](<02_Configure_Google_Workspace_for_ing.md>) · [overview ↑](<_index.md>) · section 3/3 of [Google Workspace audit activity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Lakewatch provides an API connector to ingest audit activity from Google Workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/supported-logs/google-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakewatch combines audit activity from all supported Google Workspace applications into a single table named `activities`.

| Source table | Google Workspace data | Built-in Lakewatch parser |
| --- | --- | --- |
| `activities` | Combined audit activity from all supported Google Workspace applications | `google_workspace_reports` |

The connector writes the source table to the datasource's raw destination. The built-in parser writes a separate parsed table named after the parser, unless you set a parsed destination when you configure the datasource.

### Lakewatch-managed columns

The connector adds the following columns to each raw source row:

- `lw_id`: A non-null string that Lakewatch uses as part of the primary key. The connector derives a stable, time-sortable ID from `time` and a stable hash of the source activity identity and event fields. The `activities` table uses `lw_id` and `application` as a composite primary key.
- `time`: A non-null timestamp parsed from `id.time`. The connector uses `time` as the cursor field for incremental ingestion.

The parsed table carries `lw_id` forward. The parser also assigns the parsed `time` column and adds:

- `lw_meta`: Standard Lakewatch processing metadata.
- `lw_observables`: Values extracted from fields marked as security observables in the parser.

For more information, see [Parser reference](<../parser_reference/_index.md>).

### Raw connector table schema

The `activities` table writes one row per event. Each row contains the event's type, name, status, resource IDs, and application-specific parameters, together with shared activity details such as the actor, IP address, and event time. Application-specific parameters are stored as `VARIANT`.

Schema

| Column | Data type |
| --- | --- |
| `lw_id` | `STRING` |
| `application` | `STRING` |
| `time` | `TIMESTAMP` |
| `kind` | `STRING` |
| `etag` | `STRING` |
| `id` | `STRUCT<time: STRING, uniqueQualifier: STRING, applicationName: STRING, customerId: STRING>` |
| `actor` | `STRUCT<profileId: STRING, email: STRING, callerType: STRING, key: STRING, applicationInfo: STRUCT<oauthClientId: STRING, applicationName: STRING, impersonation: BOOLEAN>>` |
| `ownerDomain` | `STRING` |
| `ipAddress` | `STRING` |
| `isAgenticAction` | `BOOLEAN` |
| `networkInfo` | `STRUCT<ipAsn: ARRAY<INT>, regionCode: STRING, subdivisionCode: STRING>` |
| `type` | `STRING` |
| `name` | `STRING` |
| `status` | `STRING` |
| `resourceIds` | `ARRAY<STRING>` |
| `parameters` | `VARIANT` |
| `userDeviceInfo` | `VARIANT` |
| `resourceDetails` | `VARIANT` |

For field definitions, see the [Admin SDK Reports API activity resource](https://developers.google.com/workspace/admin/reports/reference/rest/v1/activities).

### Parser observables

The `google_workspace_reports` parser writes nested objects as `VARIANT` and extracts the following fields into `lw_observables`.

Observables

| Field | Observable |
| --- | --- |
| `actor.email` | `email` |
| `actor.profileId` | `actor_id` |
| `ownerDomain` | `domain` |
| `ipAddress` | `ip` |

The parser also scans `parameters` by parameter name. Matching is case-insensitive.

Observables

| Parameter names | Observable |
| --- | --- |
| `user_email`, `email_monitor_dest_email`, `group_email`, `affected_email_address`, `email_forwarding_destination_address`, `grantee_email`, `recipient_email`, `organizer_email`, `guardians`, `impacted_users`, `invited_emails`, `previous_email`, `previous_course_owner`, `target_user`, `owner`, `assignee_email`, `new_assignee_email`, `group_id` | `email` |
| `domain_name`, `domain_alias`, `secondary_domain_name`, `link_domain` | `domain` |
| `web_address`, `remote_ews_url`, `task_creation_point_url`, `task_origin_space`, `target_uri`, `source_uri` | `url` |
| `email_log_search_smtp_sender_ip`, `email_log_search_smtp_recipient_ip`, `ip_address`, `actor_ip_address` | `ip` |
| `apk_sha256_hash` | `hash` |
