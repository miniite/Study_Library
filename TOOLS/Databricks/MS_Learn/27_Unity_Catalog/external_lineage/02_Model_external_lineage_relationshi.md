---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_lineage/02_Model_external_lineage_relationshi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External lineage - Model external lineage relationships

[← Requirements + Add external lineage metadata](<01_Requirements_Add_external_lineage.md>) · [overview ↑](<_index.md>) · section 2/2 of [External lineage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to add external lineage metadata to Unity Catalog so that workloads that run outside of Azure Databricks are captured in Unity Catalog data lineage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/external-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you add external lineage manually, use the following patterns to model more complex relationships:

- **Connect two Unity Catalog tables**: To specify a lineage relationship between two tables that are both registered in Unity Catalog, create an external metadata object that sits between them. Specify one table as upstream to the external metadata object and the other as downstream so that they appear connected in the lineage graph.
- **Add multiple levels of lineage**: To annotate data that passes through multiple systems before it enters Azure Databricks, create multiple external metadata objects and configure external lineage relationships between each of them.
- **Add column-level lineage**: Specify column names when you create the external metadata object, then map the source and target columns when you configure the lineage relationship.

## Limitations

- External lineage is not recorded in the lineage system tables (`system.access.table_lineage` and `system.access.column_lineage`).
- You can create up to 10,000 external metadata objects and 100,000 external lineage relationships per metastore. See [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).

## Additional resources

- [Lineage in Unity Catalog](<../data_lineage/_index.md>)
- [Track source data lineage for managed ingestion pipelines](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/source-lineage)
- [External Metadata API](https://docs.databricks.com/api/workspace/externalmetadata)
- [External Lineage API](https://docs.databricks.com/api/workspace/externallineage/createexternallineagerelationship)
- [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>)
