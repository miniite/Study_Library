---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_34900a/02_2_Utilize_open_interfaces_and_open"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for interoperability and usability - 2. Utilize open interfaces and open data formats

[← 1. Define standards for integration](<01_1_Define_standards_for_integration.md>) · [3. Simplify new use case implementation →](<03_3_Simplify_new_use_case_implementa.md>) · section 2/4 of [Best practices for interoperability and usability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Best practices for interoperability and usability on Azure Databricks: define integration standards, use open interfaces and APIs, and simplify the user experience.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/interoperability-and-usability/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use open data formats

Using an open data format means there are no restrictions on its use. This is important because it removes barriers to accessing and using the data for analysis and driving business insights. Open formats, such as those built on Apache Spark, also add features that boost performance with support for ACID transactions, unified streaming, and batch data processing. Furthermore, open source is community-driven, meaning the community is constantly working on improving existing features and adding new ones, making it easier for users to get the most out of their projects.

The primary data format used in the Data + AI Platform is Delta Lake, a [fully open data format](https://delta.io/) that offers many benefits, from reliability features to performance enhancements, see [Use a data format that supports ACID transactions](<../best_practices_3c14af/_index.md>) and [Best practices for performance efficiency](<../best_practices_84e801/_index.md>).

Because it's open source, Delta Lake has a large ecosystem. Dozens of third-party tools and applications [support Delta Lake](https://delta.io/integrations). To further enhance interoperability, [Delta tables can be read with Apache Iceberg reader clients](<../../21_Tables/iceberg_reads/_index.md>). A single copy of the data files serves both formats, ensuring the right metadata for the different readers.

### Enable secure data and AI sharing for all data assets

Sharing data and AI assets can lead to better collaboration and decision making. However, when sharing data, it's important to maintain control, protect your data, and ensure compliance with relevant data sharing laws and regulations.

[OpenSharing](<../../10_Data_sharing/opensharing/_index.md>) is an open protocol developed by Databricks for securely sharing data with other organizations, regardless of the computing platforms they use. If you want to share data with users outside of your Databricks workspace, regardless of whether they use Databricks, you can use Databricks-to-Open sharing to securely share your data. If you want to share data with users who have a Databricks workspace that is enabled for Unity Catalog, you can use Databricks-to-Databricks OpenSharing.

In both cases, you can share [tables](<../../10_Data_sharing/create_share/03_Add_tables_to_a_share.md#add-tables-to-a-share>), [views](<../../10_Data_sharing/create_share/13_Add_views_to_a_share.md#add-views-to-a-share>), [volumes](<../../10_Data_sharing/create_share/17_Add_volumes_to_a_share.md#add-volumes-to-a-share>), [models](<../../10_Data_sharing/create_share/20_Add_models_to_a_share.md#add-models-to-a-share>), and [notebooks](<../../10_Data_sharing/create_share/21_Add_notebook_files_to_a_share.md#add-notebook-files-to-a-share>).

- Use the open OpenSharing protocol for sharing data with partners.

  [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>) provides an [open solution for securely sharing live data](<../../10_Data_sharing/share_data_open.md>) from your lakehouse to any computing platform. Recipients do not need to be on the Databricks platform, on the same cloud, or on any cloud at all. OpenSharing natively integrates with Unity Catalog, enabling organizations to centrally manage and audit shared data and AI assets across the enterprise and confidently share data and AI assets that meet security and compliance requirements.

  Data providers can share live data and AI models from where they are stored in the data platform without replicating or moving it to another system. This approach reduces the operational costs of data and AI sharing because data providers don't have to replicate data multiple times across clouds, geographies, or data platforms to each of their data consumers.
- Use Databricks-to-Databricks OpenSharing between Databricks users.

  If you want to share data with users who don't have access to your Unity Catalog metastore, you can use [Databricks-to-Databricks OpenSharing](<../../10_Data_sharing/share_data_databricks.md>), as long as the recipients have access to a Databricks workspace that is enabled for Unity Catalog. Databricks-to-Databricks sharing allows you to share data with users in other Databricks accounts, across cloud regions, and across cloud providers. It's a great way to securely share data across different Unity Catalog metastores in your own Databricks account.

### Use open standards for developing agents, LLMs, and ML models

Like using an open source data format, using open standards for your AI workflows has similar benefits in terms of flexibility, agility, cost, and security.

[MLflow](https://mlflow.org/) is the largest open source AI engineering platform for agents, LLMs, and ML models. Databricks offers a fully managed and hosted version of MLflow, integrated with enterprise security features, high availability, and other Databricks workspace features such as experiment and run management and notebook revision tracking.

MLflow's comprehensive feature set for agents and LLM applications includes production-grade [observability](https://mlflow.org/docs/latest/genai/tracing), [evaluation](https://mlflow.org/docs/latest/genai/eval-monitor), [prompt management](https://mlflow.org/docs/latest/genai/prompt-registry), an [AI Gateway](https://mlflow.org/docs/latest/genai/governance/ai-gateway) for managing costs and model access, and more. For machine learning model development, MLflow provides [experiment tracking](<../../15_Machine_learning/tracking/_index.md>), [model evaluation capabilities](https://mlflow.org/docs/latest/ml/evaluation), a [production model registry](<../../15_Machine_learning/manage_model_lifecycle/_index.md>) integrated with Unity Catalog, and [model deployment tools](<../../15_Machine_learning/model_serving/_index.md>).
