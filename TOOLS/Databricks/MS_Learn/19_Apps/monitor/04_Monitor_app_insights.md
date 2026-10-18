---
id: "TOOLS/Databricks/MS_Learn/19_Apps/monitor/04_Monitor_app_insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Logging and Monitoring for Databricks Apps - Monitor app insights

[← Operational monitoring](<03_Operational_monitoring.md>) · [overview ↑](<_index.md>) · section 4/4 of [Logging and Monitoring for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Monitor logs and audit events for your Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The Insights tab is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The **Insights** tab in the app details page shows user engagement and app availability.

### Viewer tracking

The Viewers table tracks which users access your application.

Azure Databricks records a view event when a user accesses the app through the app URL or through API access. It stores data as unique per user, per app. Subsequent visits by the same user overwrite their previous record rather than creating a new row.

The last viewed timestamp follows a 30-minute OAuth session refresh cycle. Multiple visits within the session window retain the initial visit time, but the first access after the session expires overwrites the timestamp with the new visit time.

Note

In Beta, the last viewed time shows only Coordinated Universal Time (UTC).

### Uptime and health status

Monitor the following health signals to troubleshoot app availability.

- **App service health**: Whether the Azure Databricks infrastructure supporting the app is available. If unavailable, there is a service-level issue with the platform. Contact Databricks Support.
- **App availability**: Whether the specific application serves requests. If unavailable, check for deployment errors or crashes in your code.
