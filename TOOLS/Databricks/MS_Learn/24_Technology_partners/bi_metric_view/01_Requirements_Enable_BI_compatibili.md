---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/bi_metric_view/01_Requirements_Enable_BI_compatibili"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BI compatibility mode to query metric views - Requirements + Enable BI compatibility mode

[← overview](<_index.md>) · [How BI compatibility mode works →](<02_How_BI_compatibility_mode_works.md>) · section 1/5 of [Use BI compatibility mode to query metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to enable BI compatibility mode to query Databricks Unity Catalog metric views from external BI tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A Databricks SQL warehouse, or a cluster that runs Databricks Runtime 18.0 or above.
- A BI tool that supports pass-through SQL or DirectQuery connections to Azure Databricks.
- The ability to run session-level SQL configuration in the BI tool (for example, through an initial SQL script or startup command).

Enable BI compatibility mode by running the following SQL configuration command at the start of your session. The command depends on the compute you connect to:

- On a Databricks SQL warehouse:

  ```sql
  SET metric_view_bi_compatibility_mode = true;
  ```
- On a cluster:

  ```sql
  SET spark.databricks.sql.metricView.bi.compatibilityMode.enabled = true;
  ```

How you set the configuration depends on your BI tool. For example, in Tableau you can use the **Initial SQL** field in the connection dialog.

BI compatibility mode applies only to the session where you set it. Each new connection must set the configuration again.

### DirectQuery mode

BI compatibility mode requires that queries run on the Azure Databricks SQL engine. If your BI tool offers both import and direct query modes, use direct query (or live connection) so that queries pass through to Azure Databricks where the rewrite mechanism can apply.
