---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/parser_reference/04_Observables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parser reference - Observables

[← Supported types](<03_Supported_types.md>) · [Built-in and custom parsers →](<05_Built_in_and_custom_parsers.md>) · section 4/6 of [Parser reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Reference for the YAML parser format used by parser-based security log ingestion in Lakewatch, including field attributes, types, validators, and observables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/custom-logs/parser-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Marking a field with `observables` extracts its value into the shared `lw_observables` column for threat hunting. Each observable type captures a specific kind of value and populates one or more fields in `lw_observables`:

| Observable | Captures | Populates in `lw_observables` |
| --- | --- | --- |
| `ip` | IPv4 or IPv6 addresses | `ip_addresses` |
| `domain` | Domain names | `hostnames` |
| `hostname` | Hostnames, or IP addresses when the value is an IP | `hostnames`, `ip_addresses` |
| `url` | The host of a URL (a hostname or IP) | `hostnames`, `ip_addresses` |
| `hash` | MD5, SHA-1, and SHA-256 hashes | `hashes` |
| `aws_arn` | An AWS ARN, plus the account ID, instance ID, email, and username it contains | `account_ids`, `resource_ids`, `emails`, `usernames`, `device_ids` |
| `aws_account_id` | A 12-digit AWS account ID | `account_ids` |
| `aws_instance_id` | An EC2 instance ID | `device_ids` |
| `trace_id` | A request or trace ID | `request_trace_ids` |
| `username` | A username | `usernames` |
| `email` | An email address, and the username portion of it | `emails`, `usernames` |
| `net_addr` | The host of a `host:port` value (a hostname or IP) | `hostnames`, `ip_addresses` |
| `mac` | A MAC address | `mac_addresses` |
| `actor_id` | An actor ID | `actor_ids` |
| `serial_number` | A serial number | `serial_numbers` |
| `cve` | A CVE identifier, such as `CVE-2024-1234` | `cves` |
| `resource_tag` | A resource tag | `resource_tags` |
| `mitre_attack_technique` | A MITRE ATT&CK technique ID, such as `T1078` | `mitre_attack_technique_ids` |

`lw_observables` is a Lakewatch-managed `STRUCT` column added to every parsed table, with one `ARRAY<STRING>` field per observable type. Lakewatch normalizes, deduplicates, and sorts each field's values and skips invalid ones; a field with no values is `[]`. The column is present on every event, even when the parser declares no observables.

### Scan for observables

Use the optional `scan_for_observables` attribute on a `VARIANT` field to extract observables from keys anywhere in the nested value, including content not declared in `fields`. The attribute is not valid on other field types.

Map each observable type that you want to extract to an explicit matcher object. A matcher can use `equals`, `ends_with`, and `contains`; each key accepts an array of key-name strings. Key matching is case-insensitive.

```yaml
- name: request
  type: VARIANT
  scan_for_observables:
    ip:
      equals: [sourceIp, destinationIp]
      ends_with: [IpAddress]
      contains: [clientIp]
    email:
      equals: [principalEmail]
      ends_with: [Email]
```

Lakewatch recursively examines keys in the `VARIANT` value. When a key matches a configured rule, Lakewatch validates the candidate value for that observable type and adds valid values to the corresponding field in `lw_observables`. Matching uses only the rules in the parser; Lakewatch does not add built-in matching rules.

## Nested and array fields

Use `VARIANT` with `fields` for nested objects, and `ARRAY` with `element` for lists. An element is defined like a field, but without `name`, `required`, or `path`:

```yaml
- name: resources
  type: ARRAY
  path: resources
  element:
    type: VARIANT
    fields:
      - name: accountId
        type: STRING
        observables: [aws_account_id]
- name: source_ips
  type: ARRAY
  path: sourceIps
  element:
    type: STRING
    observables: [ip]
```

## Classification

A datasource can have several parsers attached. Each incoming event is matched against the parsers in the order they are declared and lands in the first parser it matches. An event matches when its required fields are present, its typed fields convert to the declared types, and all validators pass. Unmatched events are routed to a dead-letter sentinel instead of failing the pipeline.
