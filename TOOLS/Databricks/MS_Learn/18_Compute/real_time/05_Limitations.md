---
id: "TOOLS/Databricks/MS_Learn/18_Compute/real_time/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Real-Time - Limitations

[← Supported features](<04_Supported_features.md>) · [overview ↑](<_index.md>) · section 5/5 of [Lakehouse Real-Time](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use Lakehouse Real-Time (Lakehouse//RT), a serverless compute type that delivers subsecond SQL read queries on Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a query uses an unsupported feature, Lakehouse//RT returns an error naming the feature. To successfully run the query, use a serverless SQL warehouse instead.

### Tools and features

Lakehouse//RT does not yet support the following features:

- Genie
- Genie Agents
- Jobs tasks

### Table types

The following table types are not yet supported:

- System tables
- Delta Sharing tables
- Tables in Unity Catalog default storage
- External tables in Unity Catalog

Lakehouse//RT does not support the following table types:

- Hive metastore tables (managed or external)
- Foreign tables and query federation (Lakehouse Federation)
- Temporary tables
- Tables that use other data formats (CSV, JSON, Avro, Parquet, ORC, and text)

### Drivers and connectors

Lakehouse//RT does not support the Simba Spark ODBC Driver or the Databricks ODBC Driver. Use the [Databricks OSS ODBC Driver](<../../23_Developers/odbc_oss.md>) instead.

### SQL language

Lakehouse//RT runs SQL read queries in [ANSI mode](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance) only. It evaluates all implicit type coercions and casts according to strict ANSI SQL rules, and this behavior cannot be turned off. Under ANSI semantics, queries that relied on non-ANSI behavior might:

- Raise a runtime error instead of silently producing `NULL`. For example, casting a non-numeric string to a number.
- Raise an analysis-time error when there is no safe common type. For example, `COALESCE`, `CASE`, `IN`, or set operations across incompatible types.
- Return a different result type than legacy mode, because ANSI string promotion and numeric widening choose safe, lossless types.

To get predictable results, use explicit `CAST` expressions when ANSI mode implicit conversions don't produce the behavior you expect.

Lakehouse//RT does not support the following:

- **Data types:** The `GEOGRAPHY` and `GEOMETRY` data types.
- **Functions:** AI functions, Python UDFs, spatial SQL functions, and XPath and XML functions.
- **Governance:** Attribute-based access control (ABAC), including row-level security and column masking.

Lakehouse//RT is for read (`SELECT`) queries only. Write and ETL commands are not supported, including:

- **Write operations:** `INSERT`, `UPDATE`, `DELETE`, `MERGE`, and `CREATE TABLE AS SELECT` (CTAS).
- **DDL:** `CREATE`, `ALTER`, `DROP`, and other statements that create or modify objects.
- **Security statements:** `GRANT` and `REVOKE`.
- **Scripting, stored procedures, temporary tables, and multi-statement transactions.**
- **Delta Lake maintenance:** `OPTIMIZE`, `ANALYZE`, `VACUUM`, and `REFRESH`.

### Network security

Important

Lakehouse//RT runs on Azure Databricks serverless compute. To create a firewall around your cloud storage while allowing access from serverless compute, see [Configure a firewall for serverless compute access](<../../26_Security_compliance/serverless_firewall_config/_index.md>). Legacy firewall configuration methods were recently deprecated. If they are still in use, serverless compute might return a `403 Forbidden` error when trying to access your storage.

Lakehouse//RT does not yet support the following network configurations:

- [Outbound Private Link (serverless)](<../../26_Security_compliance/serverless_private_link/_index.md>)

- [Serverless egress control](<../../26_Security_compliance/manage_network_policies/_index.md>)

### Compliance

[Compliance security profiles](<../../26_Security_compliance/security_profile.md>) are not currently supported.
