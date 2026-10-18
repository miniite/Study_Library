---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/08_Managed_and_external_volumes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Managed and external volumes

[← Managed and external tables](<07_Managed_and_external_tables.md>) · [External locations →](<09_External_locations.md>) · section 8/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Managed volumes* are fully managed by Unity Catalog, which means that Unity Catalog manages access to the volume's storage location in your cloud provider account.
*External volumes* represent existing data in storage locations that are managed outside of Azure Databricks, but registered in Unity Catalog to control and audit access from within Azure Databricks. When you create an external volume in Azure Databricks, you specify its location, which must be on a path that is defined in a Unity Catalog *external location*.

Use managed volumes:

- For most use cases, to take full advantage of Unity Catalog governance capabilities.
- If you want to create tables starting from files in a volume without running `COPY INTO` or CTAS (`CREATE TABLE AS`) statements.

Use external volumes:

- To register landing areas for raw data produced by external systems to support its processing in the early stages of ETL pipelines and other data engineering activities.
- To register staging locations for ingestion, for example, using Auto Loader, `COPY INTO`, or CTAS statements.
- Provide file storage locations for data scientists, data analysts, and machine learning engineers to use as parts of their exploratory data analysis and other data science tasks, when managed volumes are not an option.
- To give Azure Databricks users access to arbitrary files produced and deposited in cloud storage by other systems, for example, large collections of unstructured data (such as image, audio, video, and PDF files) captured by surveillance systems or IoT devices, or library files (JARs and Python wheel files) exported from local dependency management systems or CI/CD pipelines.
- To store operational data, for example, logging or checkpointing files, when managed volumes are not an option.

More recommendations for using external volumes:

- Databricks recommends that you create external volumes from one external location within one schema.

Tip

For ingestion use cases in which the data is copied to another location (for example, using Auto Loader or `COPY INTO`) use external volumes. Use external tables when you want to query data in place as a table, with no copy involved.

See also [Managed versus external volumes](<../../06_Data_guides/volumes/_index.md>) and  [External locations](#external-loc).
