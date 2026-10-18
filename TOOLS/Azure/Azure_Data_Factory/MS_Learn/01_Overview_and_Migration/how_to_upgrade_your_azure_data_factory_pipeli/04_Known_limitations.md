---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration/how_to_upgrade_your_azure_data_factory_pipeli/04_Known_limitations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/01_Overview_and_Migration"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade to Fabric Data Factory - Known limitations

[← What to expect](<03_What_to_expect.md>) · [Frequently asked questions →](<05_Frequently_asked_questions.md>) · section 4/6 of [Upgrade to Fabric Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Upgrade your Azure Data Factory to Fabric at your own pace. Explore the benefits and get started with View in Fabric (Preview).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Fabric license required:** If you don't have a Fabric license, View in Fabric (Preview) takes you to sign up for a free one. If your administrator disables Fabric self-service sign-up, you can't sign up yourself. Ask your administrator to enable it or to assign you a Fabric license.

![Screenshot showing the message when Fabric self-service sign-up is blocked by tenant policy.](<../../_media/blocked_fabric_free_license_101264.png>)

A partial upgrade is a supported outcome, not a failure state. The Readiness Assessment in Fabric identifies which pipelines are affected by the items in the following list. You can upgrade the ready ones and keep the rest running in Azure Data Factory.

The following items aren't supported in the upgrade experience today. Pipelines that use these features require redesign or an alternate approach.

| Category | Out-of-scope item | Details |
| --- | --- | --- |
| **Integration runtimes** | Self-hosted integration runtime (SHIR) | Replace with the Fabric on-premises data gateway (OPDG). |
|  | Managed virtual network IR / VNet-injected IR | Use the VNet gateway in Fabric. |
|  | SQL Server Integration Services IR (SSIS IR) | SSIS IR isn't needed in Fabric. You can run SSIS packages directly from a Fabric pipeline. |
| **Workload types** | Change data capture (CDC) | Use Copy job in Fabric pipelines. |
|  | Apache Airflow assets | Reload your existing DAG files manually into Fabric Apache Airflow jobs. |
|  | U-SQL / Azure Data Lake Analytics | Deprecated services; not supported in Fabric. |
|  | Cross-cloud or Azure Machine Learning refresh workloads | Workspace identity support is in progress; these workloads don't upgrade. |
| **Connectors** | Long-tail connectors (for example, SAP ECC, SAP BW, MDX, SAP CDS) | No equivalent connectors in Fabric. Redesign required. |
|  | Marketing and finance SaaS connectors (HubSpot, Google Ads, QuickBooks, Shopify, Xero) | Not supported today. |
| **Triggers and orchestration** | Custom event triggers | Can't be upgraded. |
|  | Tumbling window triggers | Known as interval-based scheduling in Fabric. Watermark and backfill workloads must be redesigned. |
|  | Chaining or dependency triggers | Not supported yet. |
| **Security and authentication** | Advanced configurations (CMK, dual tokens, FIC flows) | Unsupported workspace identity or service principal models don't upgrade. |
|  | Certificate-based authentication (Web activity) | Requires redesign. |
|  | User-assigned managed identity (UAMI) | Use workspace identity (WI) as a workaround. |
| **Parameterization and metadata** | Dynamic linked services (parameterized connections) | Each permutation must be a separate connection. |
| **Activities and compute** | Mapping data flows (MDF) | Supported in preview. Converted to MDF transforms in Dataflow Gen2. |
|  | Web, webhook, or HTTP activities with custom authentication or headers | Complex authentication scenarios must be rebuilt manually. |
|  | Notebook pool environment settings | Not supported; upgrade is blocked. |
|  | Batch or custom activity workspace identity support | Missing workspace identity support blocks upgrade. |
|  | Copy activity upsert into Lakehouse tables | Requires copy to staging and a notebook MERGE operation. |
