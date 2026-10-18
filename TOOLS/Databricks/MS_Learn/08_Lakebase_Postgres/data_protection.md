---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/data_protection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-protection"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data protection

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-protection)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about data protection features in Lakebase Postgres, including customer-managed keys, protected branches, and private connectivity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-protection](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/data-protection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase Postgres provides data protection features to help secure your databases and control access to critical data. These features enable you to protect production environments and establish secure network connectivity between your applications and databases.

## Data protection features

| Feature | Description |
| --- | --- |
| [Customer-managed keys](<customer_managed_keys.md>) | Manage your own encryption keys to protect Lakebase project data at rest in your cloud KMS. |
| [Protected branches](<protected_branches.md>) | Configure branch protection rules to prevent accidental modifications or deletions of critical branches, ensuring the integrity of your production and staging data. |
| [Private Link for Lakebase](<private_link.md>) | If your workspace uses Private Link, Lakebase requires inbound Private Link. Postgres clients connecting from outside the workspace also require inbound Private Link for performance-intensive services. |

## Compliance

Lakebase is enabled by default for workspaces with the compliance security profile when the compliance standard is set to HIPAA, PCI-DSS, HITRUST, C5, TISAX, ISMAP, or None.

The following compliance standards are supported only in specific Azure regions:

- IRAP: `australiaeast`
- UK Cyber Essentials Plus: `uksouth`, `ukwest`

Other compliance standards are not supported.

Lakebase is SOC 2 Type 2 compliant. For our SOC reports, please ask your Databricks account team.

For per-region feature availability under a compliance standard, see the **Regional support for features** table on the standard's page, such as [PCI-DSS](<../26_Security_compliance/pci/02_Regional_support_for_features.md#regional-support-for-features>) or [HITRUST](<../26_Security_compliance/hitrust/02_Regional_support_for_features.md#regional-support-for-features>).

For more about processing protected health information (PHI) under HIPAA, see [HIPAA compliance for Lakebase](<hipaa_compliance.md>).
