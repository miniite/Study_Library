---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/industry_sap_templates"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-templates"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SAP templates overview

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-templates)

<!-- explainer:start -->
> **From Microsoft Learn** - Overview of the SAP templates
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-templates](https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-templates); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Factory and Azure Synapse Analytics pipelines provide SAP templates to quickly get started with a pattern based approach for various SAP scenarios. 

See [pipeline templates](<../13_Authoring_Deployment_and_Scenarios/solution_templates_introduction.md>) for an overview of pipeline templates.

## SAP templates summary

The following table shows the templates related to SAP connectors that can be found in the Azure Data Factory template gallery: 

| SAP Connector/Data Store | Scenario | Description |
| -- | -- | -- |
| SAP CDC | [Replicate multiple objects from SAP via SAP CDC](<../13_Authoring_Deployment_and_Scenarios/solution_template_replicate_multiple_objects.md>) | Use this template for metadata driven incremental loads from multiple SAP ODP sources to Delta tables in ADLS Gen 2 |
| SAP BW via Open Hub | [Incremental copy to Azure Data Lake Storage Gen 2](<../03_Tutorials/load_sap_bw_data/_index.md>) | Use this template to incrementally copy SAP BW data via LastRequestID watermark to ADLS Gen 2 |
| SAP HANA | Dynamically copy tables to Azure Data Lake Storage Gen 2 | Use this template to do a full copy of list of tables from SAP HANA to ADLS Gen 2 |
| SAP Table | Incremental copy to Azure Blob Storage | Use this template to incrementally copy SAP Table data via a date timestamp watermark to Azure Blob Storage |
