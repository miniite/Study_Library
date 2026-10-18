---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices/03_3_Establish_data_quality_standards"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for data and AI governance - 3. Establish data quality standards

[← 2. Unify data and AI security](<02_2_Unify_data_and_AI_security.md>) · [overview ↑](<_index.md>) · section 3/3 of [Best practices for data and AI governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Best practices for data and AI governance on Azure Databricks: unify management with Unity Catalog, control access, catalog and share data, and monitor data quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks Data + AI Platform provides robust data quality management with built-in quality controls, testing, monitoring, and enforcement to ensure accurate and useful data is available for downstream BI, analytics, and machine learning workloads.

Implementation details can be seen in [Reliability - Manage data quality](<../best_practices_3c14af/02_2_Manage_data_quality.md#2-manage-data-quality>).

### Define clear data quality standards

Defining clear and actionable data quality standards is crucial, because it helps ensure that data used for analysis, reporting, and decision-making is reliable and trustworthy. Documenting these standards helps ensure that they are upheld. Data quality standards should be based on the specific needs of the business and should address dimensions of data quality such as accuracy, completeness, consistency, timeliness, and reliability:

- Accuracy: Ensure data accurately reflects real-world values.
- Completeness: All necessary data should be captured and no critical data should be missing.
- Consistency: Data across all systems should be consistent and not contradict other data.
- Timeliness: Data should be updated and available in a timely manner.
- Reliability: Data should be sourced and processed in a way that ensures its dependability.

### Use data quality tools for profiling, cleansing, validating, and monitoring data

Leverage data quality tools for profiling, cleansing, validating, and monitoring data. These tools help in automating the processes of detecting and correcting data quality issues, which is vital for scaling data quality initiatives across large datasets typical in data lakes

When using [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>), use [expectations](<../../07_Data_Engineering/expectations/_index.md>) to define data quality constraints on the contents of a dataset. Expectations allow you to guarantee data arriving in tables meets data quality requirements and to provide insights into data quality for each pipeline update.

### Implement and enforce standardized data formats and definitions

Standardized data formats and definitions help achieve a consistent representation of data across all systems to facilitate data integration and analysis, reduce costs, and improve decision making by enhancing communication and collaboration across teams and departments. It also helps provide a structure for creating and maintaining data quality.

Develop and enforce a standard data dictionary that includes definitions, formats, and acceptable values for all data elements used across the organization.

Use consistent naming conventions, date formats, and measurement units across all databases and applications to prevent discrepancies and confusion.
