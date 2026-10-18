---
id: "TOOLS/Databricks/MS_Learn/18_Compute/real_time/04_Supported_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Real-Time - Supported features

[← Best practices](<03_Best_practices.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Lakehouse Real-Time](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to use Lakehouse Real-Time (Lakehouse//RT), a serverless compute type that delivers subsecond SQL read queries on Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Tools and interfaces

You can select Lakehouse//RT from the compute picker in any of the following Azure Databricks features:

- SQL editor
- SQL notebooks
- AI/BI Dashboards
- Catalog Explorer
- Alerts

To build AI/BI dashboards on a Lakehouse//RT warehouse, including guardrails and dashboard-specific limitations, see [Use Lakehouse Real-Time with AI/BI dashboards](<../real_time_dashboards.md>).

### Table types

Lakehouse//RT queries Unity Catalog data only. For best performance, use Unity Catalog managed tables, which provide the engine with the data layout it needs for low latency.

Lakehouse//RT supports the following table types:

- Managed tables (Delta Lake and Apache Iceberg tables)
- Materialized views and streaming tables
- Metric views

### Connectivity

Lakehouse//RT only accepts connections that use the [Statement Execution API](https://docs.databricks.com/api/statement-execution/v1/statement-execution). It does not support the legacy Thrift protocol, so a driver that connects without explicitly using the Statement Execution API receives a `501` error.

You can connect to a Lakehouse//RT warehouse in the following ways:

- **Statement Execution API:** Call the API directly from external applications. See [Statement Execution API: Run SQL on warehouses](<../../23_Developers/sql_execution_tutorial/_index.md>).
- **Databricks drivers:** The following drivers can connect using the Statement Execution API. Point the driver's HTTP path at your Lakehouse//RT warehouse, then follow the configuration listed for the driver:
  - **[Databricks SQL Connector for Python](<../../23_Developers/python_sql_connector/_index.md>):** Set `use_kernel=True`.
  - **[Databricks SQL Driver for Node.js](<../../23_Developers/nodejs_sql_driver/_index.md>):** Set `useKernel: true`.
  - **[Databricks SQL Driver for Go](<../../23_Developers/go_sql_driver/_index.md>):** Build with the `databricks_kernel` tag and set `WithUseKernel(true)`.
  - **[JDBC](<../../23_Developers/properties/_index.md>):** Set `UseThriftClient=0` in the connection URL.
  - **[ADBC driver for Power BI](<../../24_Technology_partners/adbc.md#real-time>):** Set `Implementation=2.0` and `Protocol=REST(SEA)` under **Advanced options**.
  - **[Databricks OSS ODBC Driver (Beta)](<../../23_Developers/odbc_oss.md>):** No additional configuration is required. The driver supports SQL warehouses, including Lakehouse//RT, but not all-purpose compute.
- **[Azure Databricks Excel Add-in](<../../24_Technology_partners/excel.md>):** Select your Lakehouse//RT warehouse in the add-in's compute selector. Only imports are supported.

## Pricing

For pricing information, see the [Lakehouse Real-Time pricing](<../real_time_pricing.md>) page.
