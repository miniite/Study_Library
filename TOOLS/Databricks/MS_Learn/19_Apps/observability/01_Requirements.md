---
id: "TOOLS/Databricks/MS_Learn/19_Apps/observability/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure telemetry for Databricks Apps - Requirements

[← overview](<_index.md>) · [Enable app telemetry →](<02_Enable_app_telemetry.md>) · section 1/4 of [Configure telemetry for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Send Databricks app traces, logs, and metrics to Unity Catalog tables over OpenTelemetry. Covers setup, instrumentation, queries, limits, and pricing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Your workspace must be in a supported region: `australiaeast`, `brazilsouth`, `canadacentral`, `centralindia`, `centralus`, `eastasia`, `eastus`, `eastus2`, `francecentral`, `germanywestcentral`, `japaneast`, `koreacentral`, `northcentralus`, `northeurope`, `southcentralus`, `southeastasia`, `swedencentral`, `switzerlandnorth`, `uaenorth`, `uksouth`, `westeurope`, `westus`, `westus2`, `westus3`.

- To create new telemetry target tables in Unity Catalog, you need `CAN MANAGE` permissions on the target catalog and schema, and `CREATE TABLE` on the schema.
- To write to existing telemetry target tables in Unity Catalog, you need either `CAN MANAGE` permissions on the target catalog and schema, or all account users must have `USE CATALOG`, `USE SCHEMA`, `SELECT`, and `MODIFY` on the target tables.
- Target tables must be managed Delta tables in the same region as your workspace.
- Databricks recommends enabling [predictive optimization](<../../21_Tables/predictive_optimization/_index.md>) on the telemetry target tables for better query performance.
