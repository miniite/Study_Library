---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volumes/01_Use_cases_for_volumes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are Unity Catalog volumes? - Use cases for volumes

[← overview](<_index.md>) · [Managed versus external volumes →](<02_Managed_versus_external_volumes.md>) · section 1/5 of [What are Unity Catalog volumes?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how Unity Catalog volumes govern access to non-tabular data, with managed and external options for different storage needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/](https://learn.microsoft.com/en-us/azure/databricks/volumes/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use cases for volumes include:

- Register landing areas for raw data produced by external systems to support their processing in the early stages of ETL pipelines and other data engineering activities.
- Register staging locations for ingestion. For example, using Auto Loader, `COPY INTO`, or CTAS (`CREATE TABLE AS`) statements.
- Provide file storage locations for data scientists, data analysts, and machine learning engineers to use as part of their exploratory data analysis and other data science tasks.
- Give Azure Databricks users access to arbitrary files produced and deposited in cloud storage by other systems. For example, large collections of unstructured data (such as image, audio, video, and PDF files) captured by surveillance systems or IoT devices, or library files (JARs and Python wheel files) exported from local dependency management systems or CI/CD pipelines.
- Store operational data, such as logging or checkpointing files.

For a demo of working with volumes, see [Simplify File, Image, and Data Retrieval with Unity Catalog Volumes](https://app.getreprise.com/launch/MXxjqY6/).

Important

You can't register files in volumes as tables in Unity Catalog. Volumes are intended for path-based data access only. Use tables when you want to work with tabular data in Unity Catalog.
