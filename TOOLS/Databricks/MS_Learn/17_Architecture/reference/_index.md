---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks reference architectures (download)

**Learn page, split into 3 sections** · `reference-architecture` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Downloadable Databricks reference architectures (11x17 PDFs) showing data sources, ingestion, transformation, processing, serving, analytics, and storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks reference architectures provide architectural guidance covering data sources, ingestion, transformation, querying and processing, serving, analysis, and storage.

Each reference architecture has a downloadable PDF in 11 x 17 (A3) format.

While Databricks is an open platform that integrates with a [large ecosystem of partner tools](<../../24_Technology_partners/integrations.md>), the reference architectures focus only on Azure services and the Databricks platform. The cloud provider services shown are selected to illustrate the concepts and are not exhaustive.

![Reference architecture for the Azure Databricks platform.](<../../_media/ref_arch_overview_azure_b48823_b71dd8.png>)

**[Download: Reference architecture for the Azure Databricks platform](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-architecture-databricks-on-azure.pdf)**

The Azure reference architecture shows the following Azure-specific services for ingesting, storage, serving, and analysis:

- Azure Synapse and SQL Server as source systems for Lakehouse Federation
- Azure IoT Hub and Azure Event Hubs for streaming ingest
- Azure Data Factory for batch ingest
- Azure Data Lake Storage Gen 2 (ADLS) as the object storage for data and AI assets
- Azure SQL DB and Azure Cosmos DB as operational databases
- Azure Purview as the enterprise catalog to which UC exports schema and lineage information
- Power BI as the BI tool
- Azure OpenAI can be used by Model Serving as an external LLM

## Sections (read in order)

1. [Organization of the reference architectures](<01_Organization_of_the_reference_arch.md>)
2. [Common capabilities for all workloads](<02_Common_capabilities_for_all_worklo.md>)
3. [High-level use cases for the Data + AI Platform on Azure](<03_High_level_use_cases_for_the_Data.md>)
