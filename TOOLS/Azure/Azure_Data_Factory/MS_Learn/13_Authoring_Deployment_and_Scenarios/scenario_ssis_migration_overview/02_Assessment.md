---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/scenario_ssis_migration_overview/02_Assessment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/scenario-ssis-migration-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate on-premises SSIS workloads to SSIS in ADF or Synapse Pipelines - Assessment

[← Overview](<01_Overview.md>) · [Migration →](<03_Migration.md>) · section 2/4 of [Migrate on-premises SSIS workloads to SSIS in ADF or Synapse Pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Migrate on-premises SSIS workloads to SSIS in ADF.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/scenario-ssis-migration-overview](https://learn.microsoft.com/en-us/azure/data-factory/scenario-ssis-migration-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To establish a complete migration plan, a thorough assessment will help identify issues with the source SSIS packages that would prevent a successful migration.

Data Migration Assistant (DMA) is a freely downloadable tool for this purpose that can be installed and executed locally. DMA assessment project of type **Integration Services** can be created to assess SSIS packages in batches and identify compatibility issues that are presented in the following categories:

- Migration blockers: compatibility issues that block the migration source packages to run on Azure-SSIS IR. DMA provides guidance to help you address these issues.

- Informative issues: partially supported or deprecated features that are used in source packages. DMA provides a comprehensive set of recommendations, alternative approaches available in Azure, and mitigating steps to resolve.

You get detail list of migration blockers and informative issues here.  

### Four storage types for SSIS packages

- SSIS catalog (SSISDB). Introduced with SQL Server 2012 and contains a set of stored procedures, views, and table-valued functions used for working with SSIS projects/packages.
- File System.
- SQL Server system database (MSDB).
- SSIS Package Store. A package management layer on top of two subtypes:
  - MSDB, which is a system database in SQL Server used to store SSIS packages.
  - Managed file system, which is a specific folder in SQL Server installation path used to store SSIS packages.

DMA currently supports the batch-assessment of packages stored in **File System**, **Package Store**, and **SSIS catalog** since **DMA version v5.0**.

Get [DMA](https://learn.microsoft.com/en-us/sql/dma/dma-overview), and [perform your package assessment with it](https://learn.microsoft.com/en-us/sql/dma/dma-assess-ssis).
