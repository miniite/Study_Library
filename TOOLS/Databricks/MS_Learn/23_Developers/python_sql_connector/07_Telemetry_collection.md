---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_sql_connector/07_Telemetry_collection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Connector for Python - Telemetry collection

[← API reference](<06_API_reference.md>) · [Troubleshooting →](<08_Troubleshooting.md>) · section 7/8 of [Databricks SQL Connector for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Demonstrates how to use the Databricks SQL Connector for Python, a Python library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL Connector for Python collects telemetry data to help Azure Databricks improve reliability and troubleshoot issues. Telemetry is enabled by default and collects the following operational data:

- Client environment details, such as driver version, Python runtime, and operating system
- Driver connection configurations (excluding any personally identifiable information)
- Operation latency measurements
- Execution result formats, such as inline JSON or Apache Arrow
- Operation types, such as query execution, metadata queries, or volume operations
- Error classification data
- Retry counts

Important

Azure Databricks doesn't collect query content, query results, or any personally identifiable information (PII) through telemetry.

To disable telemetry collection, set the `enable_telemetry` parameter to `0` when creating a connection.
