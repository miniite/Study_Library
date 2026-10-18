---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/apply_dataops/11_Data_governance_in_Azure_Data_Fact"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Applying DataOps to Azure Data Factory - Data governance in Azure Data Factory

[← How do you achieve DataOps in Azure Data Factory? - Other CI/CD frameworks for Azure Data Factory](<10_How_do_you_achieve_DataOps_in_Azur.md>) · [overview ↑](<_index.md>) · section 11/11 of [Applying DataOps to Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn how to apply DataOps to Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops](https://learn.microsoft.com/en-us/azure/data-factory/apply-dataops); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An important aspect of effective DataOps is data governance. For data integration ETL tools, providing data lineage and artifact relationships can provide important information for a data engineer to understand the impact of downstream changes. Data factory provides built-in related artifact views that constitute your factory implementation.

![Screenshot showing data factory related artifacts for a sample dataset.](<../../_media/related_artifacts_49c8c9.png>)

Native integration with Microsoft Purview further provides lineage, impact analysis, and data cataloging.

[Microsoft Purview](https://azure.microsoft.com/products/purview/) provides a unified data governance solution to help manage and govern your on-premises, multicloud, and software as a service (SaaS) data. It allows you to easily create a holistic, up-to-date map of your data landscape with automated data discovery, sensitive data classification, and end-to-end data lineage.  These features enable data consumers to access valuable, trustworthy data management.

![Screenshot showing the data lineage tracking possible with Microsoft Purview.](<../../_media/data_lineage_aa59cf.png>)

With native integration into your Purview Data Catalog, data factory enables easy search and discovery of data assets to use in your data integration pipelines across the full breadth of your organization’s data estate.

![Screenshot showing the Microsoft Purview Data Catalog.](<../../_media/purview_data_catalog_48ea49.png>)

You can use the main search bar from the Azure Data Factory Studio to find data assets in your Purview catalog.

![Screenshot showing Purview results from a search in the Azure Data Factory Studio search bar.](<../../_media/purview_search_cec323.png>)

## Related content

- [Automated publishing for CI/CD in Azure Data Factory](<../continuous_integration_delivery_improvements/_index.md>)
- [Source control in Azure Data Factory](<../source_control/_index.md>)
- [Azure Data Factory video library with helpful videos on using CI/CD in data factory](https://www.youtube.com/channel/UC2S0k7NeLcEm5_IhHUwpN0g/featured)
- [Hotfix data factory in Git](<../continuous_integration_delivery_hotfix_enviro.md>)
