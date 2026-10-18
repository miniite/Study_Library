---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables/03_Configure_system_table_data_retent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# System tables reference - Configure system table data retention

[← System tables relationships](<02_System_tables_relationships.md>) · [Considerations for streaming system tables →](<04_Considerations_for_streaming_syste.md>) · section 3/5 of [System tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about Azure Databricks system tables for monitoring costs, auditing activity, tracking compute, and observing data and AI workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Configurable retention for system tables is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can control access to this feature from the account-level **Previews** page by opting into the **System Tables Configurable Retention** preview. It can take up to 24 hours for the preview to be enabled on your account.

Configurable retention lets an account admin set a single retention period that applies to all supported system tables in their account.

When this Beta feature is enabled in an account, the free retention period automatically becomes 395 days for all supported system tables, replacing the table-specific periods. Account admins can then set a custom retention period from 30 to 3,650 days.

The configured retention period is free during Beta. Data retained for more than 395 days will incur storage charges when configurable retention becomes generally available.

### Supported tables

The configured retention period for your account applies to all system tables except for those in the `system.data_classification`, `system.data_quality_monitoring`, and `system.lakebase` schemas.

### Configure retention in the account console

You must be an account admin to configure system table retention. To configure the retention period:

1. In the [account console](https://accounts.azuredatabricks.net) sidebar, click **Settings**.
2. Click the **Account settings** tab.
3. In the **System Tables data retention (days)** setting, enter the retention period in days.
4. Click **Save**.

### Configure retention using the Account Settings API

You can manage system table retention with the Azure Databricks Account Settings API. You need your Azure Databricks account ID and an account admin personal access token or OAuth token. The setting name is `st_retention`.

To retrieve the current retention period, send a `GET` request to `/api/2.1/accounts/{account_id}/settings/st_retention`:

```bash
curl --request GET \
  --header "Content-Type: application/json" \
  --header "Authorization: Bearer $token" \
  "<account-console-url>/api/2.1/accounts/<account-id>/settings/st_retention"
```

The response contains the value set for the account. If an account admin hasn't configured a value, the response contains the default value of 395 days.

To change the retention period, send a `PATCH` request to `/api/2.1/accounts/{account_id}/settings/st_retention`. The following example sets the retention period to 400 days:

```bash
curl --request PATCH \
  --header "Content-Type: application/json" \
  --header "Authorization: Bearer $token" \
  --data '{
    "integer_val": {
      "value": 400
    },
    "name": "st_retention"
  }' \
  "<account-console-url>/api/2.1/accounts/<account-id>/settings/st_retention"
```

### Retention behavior

- If you increase the retention period, the change applies immediately to the tables.
- If you decrease the retention period, Azure Databricks waits seven days before applying the change. During this grace period, an account admin can correct an unintended change before historical data is permanently deleted.
- When a record exceeds the configured retention period, Azure Databricks typically deletes the record within one week.

### Limitations

- Configurable retention doesn't apply to the `system.data_classification`, `system.data_quality_monitoring`, and `system.lakebase` schemas. These system tables retain data according to their table-specific retention policies.
- Increasing the retention period does not backfill any historical data.
- In the event of a disaster or total data loss, Azure Databricks doesn't guarantee recovery of all system table data for the configured retention period.

- Configurable retention is limited to the HIPAA, HITRUST, PCI, C5, TISAX, Azure Government FedRAMP, and Azure commercial FedRAMP compliance standards. All other compliance standards are not supported.

## Where are system tables located in Catalog Explorer?

The system tables in your account are located in a catalog called `system`, which is included in every Unity Catalog metastore. In the `system` catalog, you'll see schemas such as `access` and `billing` that contain the system tables.
