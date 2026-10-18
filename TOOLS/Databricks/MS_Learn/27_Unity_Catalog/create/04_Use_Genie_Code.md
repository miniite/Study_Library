---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create/04_Use_Genie_Code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a metric view - Use Genie Code

[← Define a metric view in SQL or YAML](<03_Define_a_metric_view_in_SQL_or_YAM.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a metric view](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Create metric views in Catalog Explorer using a visual editor for fields and measures, with no SQL or YAML required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Code is an AI assistant that you open from the ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) button in the upper-right corner of the editor. Describe what you want in natural language, and Genie Code updates the metric view definition for you. Genie Code is context-aware: on the **UI** tab it updates the editor for you, and in the YAML editor it inserts YAML.

To add a single measure to an existing metric view, describe it:

Tip

Tell [Genie Code](<../../11_Genie/genie_code.md>) to do this for you:

```
add an average sales per customer measure
```

To build a complete metric view from a natural language description, describe it to Genie Code. The result is a definition similar to the [example](#sql-yaml) on this page; the exact field names and comments can vary.

Tip

Tell [Genie Code](<../../11_Genie/genie_code.md>) to do this for you:

```
Create a metric view on samples.tpch.orders joined to samples.tpch.customer on o_custkey = c_custkey. Add a field for order month by truncating the order date to the month, a field for order status that maps 'O' to Open, 'P' to Processing, and 'F' to Fulfilled, and a field for the customer market segment. Add measures for the total number of orders, the total revenue as the sum of order price, and the total revenue per unique customer. Filter to orders placed after January 1, 1990.
```

You can also create a metric view by importing a Tableau or Power BI file. See [Use Genie Code to import a Tableau or Power BI file](<../bi_tools.md#genie-code>).

## Additional resources

After creating a metric view, use the following resources to query, model, and manage your work.

- [Query metric views](<../query.md>): Query metric views from SQL editors, notebooks, dashboards, and alerts.
- [Model metric views](<../basic_modeling/_index.md>): Model sources, fields, measures, filters, and joins.
- [Manage metric views](<../manage.md>): Control access, enable collaborative editing, and manage the metric view lifecycle.
- [Metric view YAML syntax reference](<../yaml_reference/_index.md>): Reference the complete metric view YAML specification.
