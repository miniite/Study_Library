---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/alert_destinations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Alert destinations

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/)

<!-- explainer:start -->
> **From Microsoft Learn** - Export Lakewatch alerts to external systems. Lakewatch posts a record when an alert is created, and some destinations update it as the alert changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/alerts/alert-destinations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Lakewatch is in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, reach out to your Azure Databricks account team.

Lakewatch can export [alerts](<alerts.md>) to external systems. Open and track a Jira issue or a ServiceNow record, or trigger a Tines story or a webhook.

## How export works

When you configure an export destination, Lakewatch sends each alert to that destination as soon as it's created in Lakewatch. Export is one-way, from Lakewatch to the destination. A failed export affects only delivery to the external system; the alert is still created in Lakewatch.

What happens after creation depends on the destination:

- **ServiceNow and Jira** keep a record in sync with the alert: Lakewatch creates a record and updates it as the alert changes.
- **Webhooks and Tines** receive a single event when the alert is created. Delivery is at most once, with no retry if it fails and no updates afterward.

See each destination's page for its exact delivery behavior.

## Where to configure export

Configure export destinations in Lakewatch **Settings**, under **Alerts**. For the settings reference, see [Configure settings](<workspace_config.md>).

## Credentials and secrets

Destinations that use external authentication (Jira, ServiceNow, Tines) require you to store credentials in a [Unity Catalog secret](<../26_Security_compliance/unity_catalog_secrets/_index.md>). After you save the export configuration, the secret name is stored but the secret value itself is never displayed in the UI (read-only). To update a secret, rotate it in Unity Catalog; the export uses the new value on the next alert export.

### Secret permissions

The Unity Catalog privilege you need depends on the operation.

| Operation | Privilege |
| --- | --- |
| Create a secret, ahead of time or with the inline **Create secret** button | `USE CATALOG` on the catalog, and either ownership of the schema or both `CREATE SECRET` and `USE SCHEMA` on the schema |
| Update or rotate a secret's value | `WRITE SECRET` on the secret |
| Read the secret | `READ SECRET` on the secret, or on its parent schema or catalog. Lakewatch reads the secret when you save the export configuration and each time it exports an alert. |

To grant these privileges, see [Manage permissions on secrets](<../26_Security_compliance/unity_catalog_secrets/06_Manage_permissions_on_secrets.md#manage-permissions-on-secrets>).

## Destinations

| Destination | Description |
| --- | --- |
| [Jira](<jira.md>) | Create and update a Jira issue for an alert |
| [ServiceNow](<servicenow.md>) | Create and update a ServiceNow record for an alert |
| [Tines](<tines.md>) | Post a JSON event to a Tines story webhook when an alert is created |
| [Webhook](<webhook.md>) | Post each alert as a JSON payload to an HTTPS endpoint |
