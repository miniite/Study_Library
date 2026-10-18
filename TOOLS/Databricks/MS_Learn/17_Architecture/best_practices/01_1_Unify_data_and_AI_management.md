---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices/01_1_Unify_data_and_AI_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for data and AI governance - 1. Unify data and AI management

[← overview](<_index.md>) · [2. Unify data and AI security →](<02_2_Unify_data_and_AI_security.md>) · section 1/3 of [Best practices for data and AI governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Best practices for data and AI governance on Azure Databricks: unify management with Unity Catalog, control access, catalog and share data, and monitor data quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Establish a data and AI governance process

Data and AI governance is the management of the availability, usability, integrity, and security of an organization's data and AI assets. By strengthening data and AI governance, organizations can ensure the quality of the assets that are critical for accurate analytics and decision-making, help to identify new opportunities, improve customer satisfaction, and ultimately increase revenue. It helps organizations comply with data and AI privacy regulations and improve security measures, reducing the risk of data breaches and penalties. Effective data and AI governance also eliminates redundancies and streamlines data management, resulting in cost savings and increased operational efficiency.

### Design Unity Catalog for your organization

Design your metastore, catalog, and schema structure to align with your organization's governance model and data architecture.

**Choose a governance model**

- In the **centralized governance model**, your governance administrators are owners of the metastore and can take ownership of any object and grant and revoke permissions. Best for organizations with strong central IT control and strict compliance requirements.
- In a **distributed (federated) governance model**, the catalog or a set of catalogs is the data domain. The owner of that catalog can create and own all assets and manage governance within that domain. The owners of any given domain can operate independently of the owners of other domains. Best for large organizations with autonomous business units.
- In a **hybrid governance model**, combine centralized governance for sensitive data with federated governance for operational data. Best for most enterprise organizations.

**Design metastore architecture**: Deploy one metastore per cloud region for optimal performance. Assign workspaces to metastores based on regional data residency requirements. Plan for multicloud deployments by creating separate metastores for each cloud provider.

**Design catalog structure**: Choose a catalog pattern that reflects your data organization:

- **Domain-based catalogs (recommended)**: One catalog per business domain (for example, `sales`, `marketing`, `finance`).
- **Environment-based catalogs**: Separate catalogs for dev, staging, and production
- **Data lifecycle-based catalogs**: Catalogs for raw, curated, and analytics data

**Design schema structure**: Use schemas to organize data products within catalogs. For medallion architecture, create schemas for bronze, silver, and gold layers within each catalog (for example, `sales.bronze_transactions`, `sales.silver_transactions`, `sales.gold_metrics`).

For detailed Unity Catalog design guidance and implementation procedures, see [Phase 3: Design Unity Catalog architecture](<../unity_catalog/_index.md>).

The data and AI governance solution [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) is integrated into the Databricks Data + AI Platform. It supports all governance models and helps to seamlessly manage structured and unstructured data, ML models, notebooks, dashboards, and files on any cloud or platform. The [Unity Catalog best practices](<../../27_Unity_Catalog/best_practices_4be761/_index.md>) help to implement data and AI governance.

### Manage metadata for all data and AI assets in one place

The benefits of managing metadata for all assets in one place are similar to the benefits of maintaining a single source of truth for all your data. These include reduced data redundancy, increased data integrity, and the elimination of misunderstandings due to different definitions or taxonomies. It's also easier to implement global policies, standards, and rules with a single source.

As a best practice, run Databricks in a single account with a [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>). The Unity Catalog can manage data and volumes (arbitrary files), as well as AI assets such as features and AI models. The top-level container of objects in the Unity Catalog is a [metastore](<../../27_Unity_Catalog/best_practices_4be761/_index.md>). It stores data assets (such as tables and views) and the permissions that govern access to them. Use a single metastore per cloud region and do not access metastores across regions to avoid latency issues.

The metastore provides a three-level namespace to structure data, volumes and AI assets:

- [Catalog](<../../06_Data_guides/catalogs.md>)
- [Schema](<../../06_Data_guides/schemas.md>)
- [Table](<../../21_Tables/tables.md>)/[view](<../../06_Data_guides/views.md>).

Databricks recommends using [catalogs to provide segregation across your organization's information architecture](<../../27_Unity_Catalog/best_practices_4be761/_index.md>). Often this means that catalogs can correspond to software development environment scope, team, or business unit.

### Track data and AI lineage to drive visibility of the data

Data lineage is a powerful tool that helps data leaders gain greater visibility and understanding of the data in their organizations. Data lineage describes the transformation and refinement of data from source to insight. It includes the capture of all relevant metadata and events associated with the data throughout its lifecycle, including the source of the data set, what other data sets were used to create it, who created it and when, what transformations were performed, what other data sets use it, and many other events and attributes.

In addition, when you train a model on a table in Unity Catalog, you can [track the model's lineage](<../../15_Machine_learning/manage_model_lifecycle/_index.md>) to the upstream dataset(s) on which it was trained and evaluated.

Lineage can be used for many data-related use cases:

- **Compliance and audit readiness**: Data lineage helps organizations trace the source of tables and fields. This is important for meeting the requirements of many compliance regulations, such as General Data Protection Regulation (GDPR), California Consumer Privacy Act (CCPA), Health Insurance Portability and Accountability Act (HIPAA), Basel Committee on Banking Supervision (BCBS) 239, and Sarbanes-Oxley Act (SOX).
- **Impact analysis/change management**: Data undergoes multiple transformations from the source to the final business-ready table. Understanding the potential impact of data changes on downstream users becomes important from a risk management perspective. This impact can be easily determined using the data lineage captured by the Unity Catalog.
- **Data quality assurance**: Understanding where a data set came from and what transformations have been applied provides much better context for data scientists and analysts, enabling them to gain better and more accurate insights.
- **Debugging and diagnostics**: In the event of an unexpected result, data lineage helps data teams perform root cause analysis by tracing the error back to its source. This dramatically reduces troubleshooting time.

Unity Catalog captures runtime [data lineage](<../../27_Unity_Catalog/data_lineage/_index.md>) across queries running on Azure Databricks and also [model lineage](<../../15_Machine_learning/manage_model_lifecycle/_index.md>). Lineage is supported for all languages and is captured down to the column level. Lineage data includes notebooks, jobs, and dashboards related to the query. Lineage can be visualized in near real-time in the [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>).

### Add consistent descriptions to your metadata

Descriptions provide essential context for data. They help users understand the purpose and content of data tables and columns. This clarity allows them to more easily discover, identify, and filter the data they need, which is critical for effective data analysis and decision making. Descriptions can include data sensitivity and compliance information. This helps organizations meet legal and regulatory requirements for data privacy and security. Descriptions should also include information about the source, accuracy, and relevance of data. This helps ensure data integrity and promotes better collaboration across teams.

Two main features in Unity Catalog support describing tables and columns. The Unity Catalog allows to

- **[add comments](<../../06_Data_guides/comments.md>)** to tables and columns in the form of comments.

  You can also add an [AI-generated comment](<../../06_Data_guides/ai_comments.md>) for any table or table column managed by Unity Catalog to speed up the process. However, AI models are not always accurate and comments must be reviewed before saving. Databricks strongly recommends human review of AI-generated comments to check for inaccuracies.
- **[add tags](<../../06_Data_guides/tags/_index.md>)** to any securable in Unity Catalog. Tags are attributes with keys and optional values that you can apply to different securable objects in Unity Catalog. Tagging is useful for organizing and categorizing different securable objects within a metastore. Using tags also makes it easier to search and discover your data assets.

### Allow easy data discovery for data consumers

Easy data discovery enables data scientists, data analysts, and data engineers to quickly discover and reference relevant data and accelerate time to value.

Databricks [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>) provides a user interface for exploring and managing data, schemas (databases), tables, and permissions, data owners, external locations, and credentials. In addition, you can use the Insights tab in Catalog Explorer to [view the most frequent recent queries](<../../06_Data_guides/table_insights.md>) and users of any table registered in Unity Catalog.

### Govern AI assets together with data

The relationship between data governance and artificial intelligence (AI) has become critical to success. How organizations manage, secure, and use data directly impacts the outcomes and considerations of AI implementations: you can't have AI without quality data, and you can't have quality data without data governance.

Governing data and AI together improves AI performance by ensuring seamless access to high-quality, up-to-date data, leading to improved accuracy and better decision-making. Breaking down silos increases efficiency by enabling better collaboration and streamlining workflows, resulting in increased productivity and reduced costs.

Improved data security is another benefit, as a unified governance approach establishes consistent data handling practices, reducing vulnerabilities and improving an organization's ability to protect sensitive information. Compliance with data privacy regulations is easier to maintain when data and AI governance are integrated, as data handling and AI processes are aligned with regulatory requirements.

Overall, a unified governance approach fosters trust among stakeholders and ensures transparency in AI decision-making processes by establishing clear policies and procedures for both data and AI.

In the Databricks Data + AI Platform, the Unity Catalog is the central component for governing both data and AI assets:

- [Feature in Unity Catalog](<../../15_Machine_learning/feature_tables_uc/_index.md>)

  In Unity Catalog enabled workspaces, data scientists can create feature tables in Unity Catalog. These feature tables are [Delta tables](<../../21_Tables/delta/_index.md>) or [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) managed by Unity Catalog.
- [Models in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>)

  Models in Unity Catalog extends the benefits of Unity Catalog to ML models, including centralized access control, auditing, lineage, and model discovery across workspaces. Key features of models in Unity Catalog include governance for models, chronological model lineage, model versioning, and model deployment via aliases.
