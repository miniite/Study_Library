---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/opentelemetry/04_Configure_resource_attributes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenTelemetry export - Configure resource attributes

[← Configure the connection](<03_Configure_the_connection.md>) · [Vendor-specific configuration →](<05_Vendor_specific_configuration.md>) · section 4/6 of [OpenTelemetry export](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Export Lakebase Postgres metrics and logs to an OpenTelemetry Protocol (OTLP) endpoint for your observability backend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set **`service.name`** to identify your Lakebase project in your observability backend. The configured service name applies to both exported metrics and Postgres logs.

### Add custom resource attributes

You can add up to 10 custom resource attributes per project, in addition to `service.name`. The collector attaches these key-value pairs to exported metrics and logs so you can filter and group telemetry in your observability backend.

1. In the OpenTelemetry configuration form, go to **Resource attributes** and click **Add attribute**.
2. In the **Attribute 1** row, enter a key in **Enter key** and an optional value in **Enter value (Optional)**.
3. Click **Add attribute** to add more rows, up to 10 custom attributes.
4. Click **Save** to apply your changes.

For example, set `team` to `payments`, `environment` to `production`, or `cost_center` to `1234`.

To edit or rename an attribute, update its value or key. To remove an attribute, click the trash icon in its row. When editing an existing integration, re-enter its authentication credentials, then click **Save** to apply your changes.

### Attribute requirements

Custom resource attributes must meet these requirements:

- **Keys:** Each key must be unique and contain 1 to 128 characters. Use only lowercase letters (`a-z`), digits (`0-9`), underscores (`_`), periods (`.`), and hyphens (`-`).
- **Values:** Values can contain Unicode text, spaces, and punctuation, and can be empty. Control characters, such as tabs and newlines, aren't allowed.
- **Value length:** Each value can contain up to 1,024 UTF-16 code units. Most characters count as one code unit, but some characters, such as many emoji, count as two. The same value length and character requirements apply to **`service.name`**.

Set `service.name` in its separate field. You can't add it as a custom attribute key.

The following keys are reserved for Lakebase telemetry and can't be used as custom attribute keys:

- `project_id`
- `endpoint_id`
- `region_id`
- `host`
- `endpoint_type`
- `endpoint_ephemeral`
- `compute_binding_id`
- `compute_role`
- `net.peer.ip`
- Any key that starts with `k8s.`

## Save and verify

Save the integration. Within a few minutes, data appears in your backend.

Check the resource attributes on newly exported metrics and logs to verify that they include your configured `service.name` and custom attributes.
