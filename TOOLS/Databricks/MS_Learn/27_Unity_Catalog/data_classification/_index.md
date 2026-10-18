---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_classification"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data Classification

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to automatically classify and tag sensitive data in your catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-classification); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to use Databricks Data Classification in Unity Catalog to automatically classify and tag sensitive data in your catalog.

For new classifiers, changes to classification behavior, and other updates, see [Data Classification release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/data-classification/).

Data catalogs can have a vast amount of data, often containing known and unknown sensitive data. It is critical for data teams to understand what kind of sensitive data exists in each table so that they can both govern and democratize access to this data.

To address this problem, Databricks Data Classification uses an agent to automatically classify and tag tables in your catalog. This allows you to discover sensitive data and to apply governance controls over the results, using tools such as [Attribute-based access control in Unity Catalog](<../abac.md>). For a list of supported tags, see [Supported classification tags](<../data_classification_tags/_index.md>).

Using this feature, you can:

- **Classify data**: The engine uses an agentic AI system to automatically classify and tag any tables in Unity Catalog.
- **Optimize cost through intelligent scanning**: The system intelligently determines when to scan your data by leveraging Unity Catalog and the Data Intelligence Engine. This means that scanning is incremental and optimized to ensure all new data is classified without manual configuration.
- **Review and protect sensitive data**: The results display assists you in viewing classification results and protecting sensitive data by tagging and creating access control policies for each class.

Account and metastore admins can monitor classification coverage, such as the percentage of tables with sensitive data detections, on the [Data page](<../../25_Administration/data.md>) in Governance Hub.

Important

Databricks Data Classification uses [default storage](<../../25_Administration/default_storage.md>) to store classification results. You are not billed for the storage.

Databricks Data Classification uses a large language model (LLM) to assist with classification.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Use data classification](<02_Use_data_classification.md>)
3. [Classify views](<03_Classify_views.md>)
4. [View classification results](<04_View_classification_results.md>)
5. [Set up governance controls based on data classification results](<05_Set_up_governance_controls_based_o.md>)
6. [View Data Classification expenses](<06_View_Data_Classification_expenses.md>)
