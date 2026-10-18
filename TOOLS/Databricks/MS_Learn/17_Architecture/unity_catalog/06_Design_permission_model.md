---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/06_Design_permission_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Design permission model

[← Design external location strategy](<05_Design_external_location_strategy.md>) · [Hub-and-spoke design pattern →](<07_Hub_and_spoke_design_pattern.md>) · section 6/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every organization has different requirements for data access control. A common permission model involves defining clear roles with specific privileges.

**Example permission model**

- **Data curators**: Manage all data assets (for example, ownership, create, modify, delete privileges).
- **Data consumers**: Read-only access to most data assets (select privileges).
- **Data engineers**: Read-write access to development and staging environments.
- **Analysts**: Read-only access to production analytics data.

**Permission delegation**

The metastore administrator establishes and enforces permission policies by assigning and delegating access rights to users or groups based on their responsibilities. For example:

- Data curators may be granted ownership or write privileges for managing datasets.
- Consumers receive read-level permissions through group membership.
- This structure ensures consistent governance, simplifies maintenance, and supports compliance with organizational data policies.

**Best practices for permission models**

- Grant privileges to groups rather than individual users for easier management.
- Use least-privilege access (grant only the minimum permissions required).
- Document access control policies and review regularly with security teams.
- Use catalog and schema grants for coarse-grained access control.
- Use table and view grants for fine-grained access control.
- Use dynamic views and row/column filters for sensitive data.
- Audit access using system tables (`system.access.audit`).
