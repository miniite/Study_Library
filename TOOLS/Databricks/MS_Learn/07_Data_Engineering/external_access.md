---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/external_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/external-access"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access materialized views and streaming tables using external systems

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/external-access)

<!-- explainer:start -->
> **From Microsoft Learn** - Make Lakeflow pipeline datasets readable by external Delta Lake and Iceberg clients with external data access or compatibility mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/external-access](https://learn.microsoft.com/en-us/azure/databricks/ldp/external-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, materialized views and streaming tables are not available to access from external systems. Azure Databricks provides two features that allow you to make your datasets available to Delta Lake or Iceberg clients:

- **External data access** - Enabling *external data access* for pipeline-managed and standalone materialized views and streaming tables publishes external-facing metadata that allows clients to use the Unity Catalog or Iceberg REST APIs without requiring a full data copy or a separate refresh schedule. Clients must use the catalog REST APIs and support either Delta Lake 4.0.0 or above or the Iceberg V3 specification.

  For details about external data access for pipeline-managed and standalone materialized views and streaming tables, see [Enable external data access to streaming tables and materialized views](<../06_Data_guides/external_for_pipelines/_index.md>).
- **Compatibility mode** (Public Preview) - Enabling *compatibility mode* for a dataset generates a read-only version of your data at a chosen location, which must be updated when the tables are refreshed. The compatibility version includes v1 metadata for both Delta Lake and Iceberg formats along with the read-only copy of the data, allowing access for a wider range of clients (including clients that must read the table data directly, rather than through an API) at the expense of delay on data updates, and data copying costs.

  For details about compatibility mode, see [Compatibility Mode](<../06_Data_guides/compatibility_mode/_index.md>).

If your external clients support the REST APIs, Azure Databricks recommends using external data access to give those clients access to materialized views or streaming tables. For a wider range of clients, especially older clients, and other Unity Catalog managed tables, use compatibility mode.

| Capability | External data access | Compatibility mode |
| --- | --- | --- |
| Data copy | No data copy required. | Data copy required. |
| Consistency | Read-after-write consistency. External clients see changes as soon as they happen in the dataset. | Updates happen on a schedule. By default, the compatibility table updates hourly. This can be set to update immediately after a change to the source table, but it is still delayed by data-copy time. |
| Access | Requires "modern" REST API access. Supports Delta 4.0.0 or above catalog APIs or Iceberg v3 specification APIs (requires support of deletion vectors). | Compatible with all Delta Lake or Iceberg clients. |
| Single table object | Materialized views and streaming tables appear as managed tables with the same name as the original dataset to the external clients. | Compatibility tables appear as a new table in a new location to the external clients. |
| Table type support | Supports materialized views and streaming tables managed by a Lakeflow pipeline or created as standalone objects. | Supports materialized views and streaming tables, whether managed by a Lakeflow pipeline or standalone, and any other Unity Catalog managed tables. |
| Cost | The cost of maintaining the external-facing metadata is part of the refresh cost for the materialized view or streaming table. This is generally under 1% of the cost and time for the refresh. | The majority of the cost for compatibility mode is the cost of transferring the legacy data to the new location. |

## Additional resources

- To learn about accessing Databricks data from external systems in general, see [Access Databricks data using external systems](<../06_Data_guides/external_access.md>).
- [Enable external data access to streaming tables and materialized views](<../06_Data_guides/external_for_pipelines/_index.md>)
- [Compatibility Mode](<../06_Data_guides/compatibility_mode/_index.md>)
