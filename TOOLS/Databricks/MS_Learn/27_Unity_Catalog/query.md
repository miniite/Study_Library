---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/query"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/query"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query metric views

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/query)

<!-- explainer:start -->
> **From Microsoft Learn** - Query metric views with the MEASURE function from SQL editors, notebooks, dashboards, and alerts, grouping and filtering by any field at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/query](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/query); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can query metric views like standard views from any SQL editor attached to a SQL warehouse or compute resource running a supported runtime. Metric views enable flexible grouping and filtering. You can analyze measures across any combination of fields (also called dimensions) at runtime without pre-computing every aggregation. The queries on this page demonstrate common query patterns.

## Query measures and fields

All measure evaluations in a metric view query must use the `MEASURE` aggregate function. For complete details and syntax, see [`measure` aggregate function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/measure). In Databricks Runtime 18.1 and above, you can also use [agg](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/agg).

Note

To select all fields and measures from a metric view, explicitly list each field and wrap each measure with the `MEASURE()` aggregate function. Because measures require the `MEASURE()` function to evaluate properly, you must specify individual columns rather than using `SELECT *`.

### Query with grouping

```sql
SELECT
  `Order Month`,
  `Order Status`,
  MEASURE(`Order Count`),
  MEASURE(`Total Revenue`)
FROM orders_metric_view
GROUP BY ALL
ORDER BY `Order Month`;
```

### Query with filtering

```sql
SELECT
  o_orderpriority,
  MEASURE(`Total Revenue`),
  MEASURE(`Total Revenue per Customer`)
FROM orders_metric_view
WHERE `Order Status` = 'Fulfilled'
GROUP BY o_orderpriority;
```

### Query with other tables

Metric views cannot be directly joined with other tables at query time. To join a metric view with another table, wrap the metric view query in a CTE, then join the CTE result:

```sql
WITH orders AS (
  SELECT
    o_custkey,
    MEASURE(`Order Count`) AS order_count,
    MEASURE(`Total Revenue`) AS total_revenue
  FROM orders_metric_view
  GROUP BY o_custkey
)
SELECT
  c.c_mktsegment,
  orders.order_count,
  orders.total_revenue
FROM orders
JOIN samples.tpch.customer c ON orders.o_custkey = c.c_custkey
ORDER BY c.c_mktsegment;
```

## Query a metric view with parameters

To query a metric view that defines [parameters](<yaml_reference/03_Parameters.md#parameters>), call it as a table-valued function and pass each parameter as a named argument. For details and examples, see [Query a metric view with parameters](<use_parameters.md#query-parameterized>).

## View metric view definition and metadata

The following query returns the full YAML definition for a metric view, including measures, fields, joins, and [agent metadata](<agent_metadata/_index.md>). The `AS JSON` parameter is optional. For complete syntax details, see [JSON formatted output](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table#json-formatted-output).

```sql
DESCRIBE TABLE EXTENDED <catalog.schema.metric_view_name> AS JSON
```

The complete YAML definition is shown in the **View Text** field in the results. Each column contains a **metadata** field that holds agent metadata.

## Consume metric views in tools

You can also use metric views throughout the Azure Databricks workspace and in external tools:

| Tool | Description |
| --- | --- |
| [AI/BI dashboards](<../16_Business_intelligence/datasets/02_Add_a_SQL_dataset.md#use-metric-views>) | Use metric views to deliver accurate, explainable analytics. The `MEASURE()` function is applied automatically, and agent metadata such as synonyms, display names, and formatting is surfaced in the UI. |
| [Genie Agents](<../11_Genie/set_up/_index.md>) | Use metric views in Genie Agents to enable accurate, explainable AI-powered analytics. |
| [Alerts](<../09_Data_warehousing/query_patterns.md#metric-views>) | Monitor metric view measures and trigger notifications when thresholds are crossed. |
| [Query analysis](<../09_Data_warehousing/query_profile/_index.md>) | Use the query profile to troubleshoot and optimize metric view queries. |
| [JDBC and ODBC](<../23_Developers/metadata.md>) | Access metric views through JDBC and ODBC connections. Metadata APIs expose the metric view structure to external BI and analytics tools. |
| [External BI tools](<bi_tools.md>) | Query metric views from Power BI, Tableau, Sigma, and other BI tools using custom SQL or BI compatibility mode. |
| [Excel Add-in](<../24_Technology_partners/query_data/_index.md>) | Query metric views from Microsoft Excel using the Azure Databricks Excel Add-in. |
| [Google Sheets](<../24_Technology_partners/query_data_821588/_index.md>) | Query metric views from Google Sheets using the Databricks connector. |

## Additional resources

- [Manage metric views](<manage.md>)
- [Model metric views](<basic_modeling/_index.md>)
- [Use metric views](<../16_Business_intelligence/datasets/02_Add_a_SQL_dataset.md#use-metric-views>)
- [Create a Genie Agent](<../11_Genie/set_up/_index.md>)
