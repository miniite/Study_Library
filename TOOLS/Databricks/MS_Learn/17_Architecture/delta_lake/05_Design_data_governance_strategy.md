---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/delta_lake/05_Design_data_governance_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 6: Design Delta Lake architecture - Design data governance strategy

[← Hub-and-spoke medallion design](<04_Hub_and_spoke_medallion_design.md>) · [Delta Lake architecture recommendations →](<06_Delta_Lake_architecture_recommenda.md>) · section 5/7 of [Phase 6: Design Delta Lake architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Design Delta Lake storage architecture, medallion architecture patterns, and data governance strategies for your Azure Databricks lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data governance ensures data quality, discoverability, and compliance across Databricks. Design governance strategies appropriate for your organization's maturity and requirements.

### Data quality strategy

Regardless of the medallion architecture variant, data quality must improve as data progresses through the layers. Consequently, trust in the data will subsequently increase from a business perspective.

**Data quality tools**

- **Constraints**: Ensure that the quality and integrity of data added to a table are automatically verified.
- **Primary and foreign keys**: Encode relationships between fields in tables (informational, not enforced).
- **Expectations**: Prevent data quality issues from trickling downstream (currently with Lakeflow pipelines, soon with all Unity Catalog tables).
- **Lakehouse Monitoring**: Monitor the statistical properties and quality of the data in all tables in your account.

**Data quality best practices**

- Implement data quality checks at bronze ingestion (for example, schema validation, null checks).
- Enforce stricter quality rules as data moves to silver and gold.
- Monitor data quality metrics and trends over time.
- Define data quality SLAs for critical datasets.
- Automate alerting for data quality violations.

### Avoid data silos

Data movement, copy, and duplication take time and may decrease the quality of the data in the lakehouse, especially when it leads to data silos. To make the distinction clear between data copy vs. data silo, a standalone or throwaway copy of data is not harmful on its own. It is sometimes necessary to boost agility, experimentation, and innovation. When these copies become operational with downstream business data products dependent on them, they become data silos. These silos soon become out of sync, ultimately leading to a less trustworthy data lake.

**Best practices to avoid data silos**

- Use Unity Catalog views and OpenSharing instead of copying data.
- Establish a single source of truth for each dataset.
- Discourage department-level data copies and duplicates.
- Use Unity Catalog lineage to track data dependencies.
- Retire redundant datasets regularly.

### Data catalog and discovery

Unity Catalog provides data discovery and lineage for usability and data governance.

**Data discovery**

Users of all business areas, especially in a self-service model, need to be able to discover relevant data. Therefore, the lakehouse needs a data catalog that covers all business-relevant data. The primary goals of a data catalog are to:

- Enable users to search for and discover datasets.
- Provide metadata, descriptions, and documentation for datasets.
- Show data lineage from source to consumption.
- Display data quality metrics and freshness information.

**Data lineage**

Track the data lineage precisely so that users can explain how data arrived at their current shape and form. Unity Catalog automatically captures lineage for:

- Table-to-table dependencies.
- Notebook and job executions that read or write data.
- Upstream source systems.
- Downstream consumers and data products.

**Best practices for data catalog**

- Add descriptions and tags to all catalogs, schemas, and tables.
- Document data owners and subject matter experts.
- Use Unity Catalog search to enable data discovery.
- Review and update metadata regularly.
- Use lineage to understand data dependencies before making changes.
