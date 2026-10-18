---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices/02_2_Unify_data_and_AI_security"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for data and AI governance - 2. Unify data and AI security

[← 1. Unify data and AI management](<01_1_Unify_data_and_AI_management.md>) · [3. Establish data quality standards →](<03_3_Establish_data_quality_standards.md>) · section 2/3 of [Best practices for data and AI governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Best practices for data and AI governance on Azure Databricks: unify management with Unity Catalog, control access, catalog and share data, and monitor data quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/data-governance/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Centralize access control for all data and AI assets

Centralizing access control for all data assets is important because it simplifies the security and governance of your data and AI assets by providing a central place to administer and audit access to these assets. This approach helps in managing data and AI object access more efficiently, ensuring that operational requirements around segregation of duty are enforced, which is crucial for regulatory compliance and risk avoidance.

The Databricks Data + AI Platform provides data access control methods that describe which groups or individuals can access which data. These are policy statements that can be extremely granular and specific, down to the definition of each record that each individual has access to. Or they can be very expressive and broad, such as all financial users can see all financial data.

The Unity Catalog centralizes access controls for all [supported securable objects](<../../27_Unity_Catalog/privileges_reference/_index.md>) such as tables, files, models, and many more. Every securable object in Unity Catalog has an owner. The owner of an object has all privileges on the object, as well as the ability to grant privileges on the securable object to other principals. Unity Catalog allows you to [manage privileges](<../../27_Unity_Catalog/manage_privileges/_index.md>) and to configure access control by using SQL DDL statements.

The Unity Catalog uses [row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>) for fine-grained access control. Row filters allow you to apply a filter to a table so that subsequent queries return only rows for which the filter predicate evaluates to true. Column masks allow you apply a masking function to a table column. The masking function gets evaluated at query runtime, substituting each reference to the target column with the results of the masking function.

For further information see [Security, compliance & privacy - Manage identity and access using least privilege](<../best_practices_260300.md#1-manage-identity-and-access-using-least-privilege>).

### Configure audit logging

Audit logging is important because it provides a detailed account of system activities (user actions, changes to settings, and so on) that could affect the integrity of the system. While standard system logs are designed to help developers troubleshoot problems, audit logs provide a historical record of activity for compliance and other business policy enforcement purposes. Maintaining robust audit logs can help identify and ensure preparedness in the face of threats, breaches, fraud, and other system issues.

Databricks provides access to [audit logs](<../../25_Administration/audit_logs_05dc40/_index.md>) of activities performed by Databricks users, allowing your organization to monitor detailed Databricks usage patterns. There are two types of logs, Workspace-level audit logs with workspace-level events and account-level audit logs with account-level events.

You can also [enable verbose audit logs](<../../25_Administration/verbose_logs.md>) are additional audit logs recorded whenever a query or command is run in your workspace.

### Audit data platform events

Audit logging is important because it provides a detailed account of system activities. The Data + AI Platform has audit logs for the metadata access (hence data access) and for data sharing:

- Unity Catalog [captures an audit log](<../../25_Administration/audit_logs_05dc40/_index.md>) of actions performed against the metastore. This enables admins to access fine-grained details about who accessed a given dataset and what actions they performed.
- For secure sharing with OpenSharing, Azure Databricks provides [audit logs to monitor OpenSharing events](<../../10_Data_sharing/audit_logs.md>), including:
  - When someone creates, modifies, updates, or deletes a share or a recipient.
  - When a recipient accesses an activation link and downloads the credential.
  - When a recipient accesses shares or data in shared tables.
  - When a recipient's credential is rotated or expires.
