---
id: "TOOLS/Databricks/MS_Learn/25_Administration/assistant"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Code system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/assistant)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Genie Code system table to monitor adoption and usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/assistant](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page includes a schema reference of the Genie Code events system table and an example that uses the data in a dashboard. Each row in this system table represents a message sent by a user in either Genie Code window or the in-cell Assistant. For more information about the Genie Code, see [Genie Code](<../11_Genie/genie_code.md>).

**Table path**: This system table is located at `system.access.assistant_events`.

Note

As of May 7, 2026, this system table records only user-submitted Genie Code interactions, such as chat threads and the inline assistant. Background and automated requests are no longer logged as events. These include autocomplete (ghost text), quick-fix classifiers, automatic renaming, agent-search indexing, and evaluation and safety checks.

Because these requests were logged before May 7, 2026, daily event counts from earlier dates can appear higher than actual user activity. A decrease in counts around this date is expected and does not indicate a drop in usage.

## Assistant events schema

The Genie Code events system table uses the following schema:

| Event | Data type | Description | Example |
| --- | --- | --- | --- |
| `event_id` | string | A unique ID for this event. | `80899c5dfe4b6b9505f3ea5a90e9c97f7ab9fa8f` |
| `account_id` | string | ID of the account. | `ca886134-876c-4671-a38b-332edf48c602` |
| `workspace_id` | string | ID of the workspace. | `2548836972759138` |
| `event_time` | timestamp | Time that the event happened. Timezone information is recorded at the end of the value with `+00:00` representing UTC. | `2024-01-05T00:00:00.000+00:00` |
| `event_date` | string | Date that the event happened. | `2024-01-05` |
| `user_agent` | string | Origination of request. | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36` |
| `initiated_by` | string | Email of the user initiating the request. | `abc@databricks.com` |

## Genie Code sample dashboard

Use system table data to monitor the adoption of Genie Code. The dashboard shows the following:

- Active users by day and month
- Active users per workspace
- Top users overall
- Submission data: per workspace and total

![Example of a dashboard showing usage data for Genie Code](<../_media/assistant_usage_dashboard_org_655f27_76eb4a.png>)

To visualize the system table activity for Genie Code, download the [Genie Code sample dashboard file](https://github.com/databricks-demos/dbdemos-notebooks/blob/main/product_demos/Unity-Catalog/uc-04-system-tables/_resources/dashboards/genie-code-metrics.lvdash.json) from GitHub.

After you download the JSON file, import the dashboard into your workspace. For instructions on importing dashboards, see [Import a dashboard file](<../16_Business_intelligence/import_export.md#import>).
