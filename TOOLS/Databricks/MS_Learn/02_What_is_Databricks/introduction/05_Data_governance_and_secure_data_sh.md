---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/introduction/05_Data_governance_and_secure_data_sh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/introduction/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks? - Data governance and secure data sharing

[← Data warehousing, analytics, and BI](<04_Data_warehousing_analytics_and_BI.md>) · [DevOps, CI/CD, and task orchestration →](<06_DevOps_CI_CD_and_task_orchestratio.md>) · section 5/6 of [What is Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn what the Azure Databricks Data + AI Platform is.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/introduction/](https://learn.microsoft.com/en-us/azure/databricks/introduction/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog provides a unified data governance model for the data lakehouse. Cloud administrators configure and integrate coarse access control permissions for Unity Catalog, and then Azure Databricks administrators can manage permissions for teams and individuals. Privileges are managed with access control lists (ACLs) through either user-friendly UIs or SQL syntax, making it easier for database administrators to secure access to data without needing to scale on cloud-native identity access management (IAM) and networking.

Unity Catalog makes running secure analytics in the cloud simple, and provides a division of responsibility that helps limit the reskilling or upskilling necessary for both administrators and end users of the platform. See [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>).

The lakehouse makes data sharing within your organization as simple as granting query access to a table or view. For sharing outside of your secure environment, Unity Catalog features a managed version of [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>).
