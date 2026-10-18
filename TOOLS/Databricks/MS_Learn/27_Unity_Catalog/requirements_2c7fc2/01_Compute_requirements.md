---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/requirements_2c7fc2/01_Compute_requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/requirements"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Requirements, quotas, and limitations for row filter and column mask policies - Compute requirements

[← overview](<_index.md>) · [ABAC limitations →](<02_ABAC_limitations.md>) · section 1/2 of [Requirements, quotas, and limitations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - ABAC compute requirements, policy quotas, and limitations including views, materialized views, OpenSharing, and AI Search in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/requirements](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/requirements); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use ABAC policies, you must use one of the following compute configurations:

- [Serverless compute](<../../18_Compute/serverless.md>)
- [Standard compute](<../../18_Compute/standard_overview.md>) on Databricks Runtime 16.4 or above
- [Dedicated compute](<../../18_Compute/dedicated_overview.md>) on Databricks Runtime 16.4 or above with [fine-grained access control filtering enabled](<../../18_Compute/single_user_fgac/_index.md>)

For guidance on running workloads that require older runtimes, see [Access from older runtimes](#access-from-older-runtimes).

## Governed tags requirement

ABAC policies use governed tags, not ungoverned tags. Governed tags are defined at the account level with access controls that determine who can create, assign, and manage them. For full details, see [Governed tags](<../governed_tags/_index.md>).

Note

After assigning or modifying a tag, it can take a few minutes for the change to take effect.

## Policy quotas

| Resource | Limit |
| --- | --- |
| Policies per metastore (all objects) | 10,000 |
| Policies per metastore, attached directly (Beta) | 100 |
| Policies per catalog | 100 |
| Policies per schema | 100 |
| Policies per table | 50 |
| Principals per policy (applies to `TO` and `EXCEPT` clauses) | 20 |
| Column conditions per `MATCH COLUMNS` clause (row filter policies) | 6 |
| Column conditions per `MATCH COLUMNS` clause (column mask policies) | 3 |

For more details, including governed tags quotas, see [Service limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
