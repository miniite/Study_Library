---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/oracle/05_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Oracle - Troubleshooting

[← Supported pushdowns](<04_Supported_pushdowns.md>) · [overview ↑](<_index.md>) · section 5/5 of [Run federated queries on Oracle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Oracle data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle](https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### ORA-01882: timezone region not found

When you connect to Oracle instances 11.2.0.3.0 and later that do not have a time zone value of `Etc/UTC`, the connection can fail with the error `ORA-01882: timezone region not found`. This occurs when the Oracle server does not recognize the named time zone region that the connection reports at logon.

To resolve this error, Databricks recommends the following, in order:

1. Update the time zone files on the Oracle server so that it recognizes the region name. This is the preferred, permanent fix. See [Oracle Support - ORA-01882](https://support.oracle.com/knowledge/Oracle%20Database%20Products/412160_1.html).
2. If you cannot update the Oracle server, set the [`timezone_as_region`](#connection) connection option to `false`. The connection then reports a fixed UTC offset instead of a region name, which avoids the error. A fixed offset does not follow seasonal time changes, so `TIMESTAMP WITH LOCAL TIME ZONE` values are not adjusted for daylight saving time.

## License

The Oracle driver and other necessary Oracle jars are governed by the no-clickthrough [FDHUT](https://download.oracle.com/otn-pub/otn_software/jdbc/FDHUT_LICENSE.txt) license.

## Additional resources

- [Join pushdown in Lakehouse Federation](<../performance_recommendations/_index.md>)
- [Networking recommendations for Lakehouse Federation](<../networking.md>)
- [Query external databases using the `remote_query` function](<../remote_queries/_index.md>)
