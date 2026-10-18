---
id: "TOOLS/Databricks/MS_Learn/25_Administration/network"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Network access events system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/network)

<!-- explainer:start -->
> **From Microsoft Learn** - A reference guide for using the network access system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/network](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The network access events tables record events where network access is denied. Each row represents an individual event, such as a blocked outbound request to an external domain or a blocked inbound request from a restricted IP. With [extended network traffic logs](#extended-network-traffic-logs), the outbound table can also record allowed events.

## Outbound network access events system table schema

The outbound network access events table records events where outbound access from a workspace to an external destination is denied by an egress policy. For example, if a user attempts to access "google.com" from a notebook and fails, the event is logged.

**Table path**: This system table is located at `system.access.outbound_network`.

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the Databricks account | `7af234db-66d7-4db3-bbf0-956098224879` |
| `workspace_id` | string | The ID of the workspace where the event occurred | `1234567890123456` |
| `event_id` | string | The ID of the event | `db52a413-7a0a-4d49-b742-7ae5f06bc4b2` |
| `destination_type` | string | The type of destination. Possible values are `DNS`, `IP`, and `STORAGE` | `DNS` |
| `destination` | string | Details of the blocked destination. Depending on the destination type, the value could be a domain name, IP address, or storage location. | `google.com` |
| `dns_event` | struct | Details about the DNS destination. Only populates for DNS destinations, otherwise the field is `NULL`. | `{ "domain_name":"google.com", "rcode": 3 }` |
| `storage_event` | struct | Details about the storage destination. Only populates for storage destinations, otherwise the field is `NULL`. | `{ "hostname":"s3://some-bucket", "path": "/some-path", "rejection_reason": "storage-bucket-path-denied" }` |
| `event_time` | timestamp | Timestamp when the event took place | `2024-05-01T01:01:01.123` |
| `access_type` | string | Type of access event that occurred. | `DROP` |
| `network_source_type` | string | The specific product or service used within the workspace where the event occurred. | `DBSQL`, `General Compute`, `MLServing`, `ML Build`, `Apps` |

### Sample queries

The following sample queries help you gain insight into denial logs in your account:

- [Get all the denial logs for a given workspace for a given time range](#get-all-the-denial-logs-for-a-given-workspace-for-a-given-time-range)
- [To drill down for a given error](#to-drill-down-for-a-given-error)

#### Get all the denial logs for a given workspace for a given time range

```sql
SELECT
    event_id, destination_type, destination, event_time
FROM
    system.access.outbound_network
WHERE
    event_time > '2025-09-25'
    AND event_time < '2025-09-26'
    AND account_id = :account_id
    AND workspace_id = :workspace_id;
```

#### To drill down for a given error

```sql
SELECT
    storage_event.hostname, storage_event.path, storage_event.rejection_reason
FROM
    system.access.outbound_network AS storage_event
WHERE
    event_time > '2024-09-25'
    AND event_time < '2024-09-26'
    AND account_id = <id>
    AND workspace_id = <id>
    AND destination = 'storage path';
```

## Inbound network access events system table schema

The inbound network access events table records events where inbound access to a workspace is denied by an ingress policy. For example, if a user attempts to connect to a workspace from a blocked IP address, the failed attempt is logged.

**Table path**: This system table is located at `system.access.inbound_network`.

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the Databricks account. | `7af234db-66d7-4db3-bbf0-956098224879` |
| `workspace_id` | string | The ID of the workspace where the event occurred. | `1234567890123456` |
| `event_id` | string | The ID of the event. | `db52a413-7a0a-4d49-b742-7ae5f06bc4b2` |
| `request_path` | string | The destination of the request. | `/compute` |
| `source` | struct | The source of the request. Contains IP, private link, and related attributes. | `{ "ip": "10.0.0.1", "private-link": "some-pl-id" }` |
| `authenticated_as` | string | The authenticated identity of the request. Must be one of the following:   - `<user>@<domain-name>` - `<sp-application-id>` - group\_name | `user@databricks.com` |
| `event_time` | timestamp | Timestamp when the event took place. | `2024-05-01T01:01:01.123` |
| `policy_outcome` | string | Type of access event outcome. Possible values are `DENY` or `DENY_DRY_RUN`. | `DENY` |
| `rule_label` | string | Identifies which ingress rule denied the request. | `block-external-ips` |

### Sample queries

The following sample queries help you analyze ingress denial logs in your account:

#### Get all denied inbound requests for the last 2 hours

```sql
SELECT *
FROM system.access.inbound_network
WHERE event_time >= current_timestamp() - interval 2 hour
ORDER BY event_time DESC;
```

#### Count denied requests by source IP

```sql
SELECT
    source.ip,
    COUNT(*) AS deny_count
FROM
    system.access.inbound_network
WHERE
    event_time >= '2025-09-01'
    AND event_time < '2025-09-02'
    AND account_id = <id>
    AND workspace_id = <id>
GROUP BY
    source.ip
ORDER BY
    deny_count DESC;
```

#### To drill down for a given error

```sql
SELECT
    request_path,
    source.ip AS source_ip,
    authenticated_as,
    policy_outcome,
    rule_label
FROM
    system.access.inbound_network
WHERE
    event_time > '2025-09-01'
    AND event_time < '2025-09-02'
    AND account_id = <id>
    AND workspace_id = <id>
    AND request_path = '/compute';
```

## Extended network traffic logs

Extended network traffic logs is in Private Preview. This feature extends `system.access.outbound_network` to include allowed outbound network access events, in addition to existing denial logs.

Extended network traffic logs also introduce `system.access.outbound_traffic`, a new system table for outbound traffic flow logs. Outbound traffic flow logs only capture private network gateway traffic.

To request access, contact your Azure Databricks account team. See [Extended network traffic logs](https://learn.microsoft.com/en-us/azure/databricks/security/network/extended-network-traffic-logs).
